---
name: factorybot-fixer
description: Ruby/Rails のテストファイル (spec/, test/) を編集・レビューする際、FactoryBot の `create` / `build` / `build_stubbed` を文脈に応じて使い分け、テストを安全に高速化する。`create(:...)`, `create_list`, `let!` を含む slow spec の改善、新規 spec 作成時のファクトリ選択、CI 時間短縮の依頼で適用する。
metadata:
  version: 0.1.0
---

# factorybot-fixer

FactoryBot で書かれた Ruby/Rails のテストを、振る舞いを変えずに高速化するためのスキル。
`create` を機械的に `build_stubbed` へ置換するのではなく、そのオブジェクトが何に使われているかから
安全な最弱手段 (cheapest safe option) を選ぶ。

---

## 0. 一行サマリ

デフォルトは `build_stubbed`。DB を触る必要が判明したら段階的に `build` `create` へ昇格させる。

DB アクセスは I/O であり、Rails のテストスイートで支配的なコスト。`build_stubbed` は DB に
一切触らずに `persisted?` が true を返す擬似永続オブジェクトを返すため、ビュー・シリアライザ・
Policy・純粋なモデルメソッドのテストに対しては桁違いに速い。

---

## 1. 3 つの選択肢の差分

| 観点 | `create` | `build` | `build_stubbed` |
|---|---|---|---|
| DB INSERT | あり | なし | なし |
| `.id` | 実 ID | `nil` | 偽の ID (高い値、ユニーク) |
| `persisted?` | true | false | true |
| `new_record?` | false | true | false |
| save 系コールバック (`before_save` / `after_save` / `after_create` / `after_commit`) | 走る | 走らない | 走らない |
| `after_initialize` / `before_validation` | 走る | 走る | 走る |
| `validates_uniqueness_of` (DB 走査) | 効く | 効かない (DB に行が無い) | 効かない |
| `.reload` / `.save` / `.update` | 動く | エラー または DB INSERT | `.save` を呼ぶと RuntimeError |
| `Model.where(...).find(...)` で見える | 見える | 見えない | 見えない |
| `has_many` で関連を `<<` | 動く (DB 経由) | 配列に積めるが永続しない | 配列にスタブが入る |
| 概算速度 | 1x | 5〜10x | 20〜100x |

`build_stubbed` で `.save` を呼ぶと `FactoryBot::Strategy::Stub#save` が RuntimeError を投げる。
これは壊れたのではなく「DB に行かない契約」を守っているサイン。テスト対象のコードが
本当に永続化を必要としているなら、`build_stubbed` ではなく `create` を選ぶべき。

---

## 2. 判定フロー

このスキルが呼ばれたときに従う手順。

### Step 1: 対象を絞る

```bash
rg -n 'FactoryBot\.(create|build)|(^|\W)(create|build|create_list|build_list)\(' spec/
```

`create` / `create_list` / `let!(:x) { create(...) }` を優先候補とする。
`build` / `build_stubbed` は既に最適化されているので原則触らない。

### Step 2: 各 `create(:foo)` に対して下の質問を順に評価

最初に Yes が出た時点で確定し、以降の質問はスキップする。

```mermaid
flowchart TD
    Q1{".reload / .save / .update<br/>/ .destroy を呼ぶか"} -->|Yes| KEEP1[create を維持]
    Q1 -->|No| Q2{"被テストコードが<br/>DB クエリを発行するか<br/>(Model.where, find, count)"}
    Q2 -->|Yes| KEEP2[create を維持]
    Q2 -->|No| Q3{"after_create / after_commit<br/>系コールバックの副作用を<br/>テストが assert するか"}
    Q3 -->|Yes| KEEP3[create を維持]
    Q3 -->|No| Q4{"DB レベル制約<br/>(uniqueness / FK / NOT NULL)<br/>を検証するか"}
    Q4 -->|Yes| KEEP4[create を維持]
    Q4 -->|No| Q5{"has_many 関連経由で<br/>SQL クエリしているか"}
    Q5 -->|Yes| KEEP5[create を維持]
    Q5 -->|No| Q6{"belongs_to の存在で<br/>バリデーションが通る必要<br/>(custom validation 無し)"}
    Q6 -->|Yes| BUILD["build を採用<br/>(親も build に揃える)"]
    Q6 -->|No| Q7{"before_validation /<br/>after_initialize の副作用を<br/>テストが見ているか"}
    Q7 -->|Yes| BUILD2[build を採用]
    Q7 -->|No| STUB[build_stubbed に置換]
```

詳細な分岐は `references/decision-tree.md` を参照。

### Step 3: `let!` の見直し

`let!(:x) { create(:foo) }` は宣言された時点で eager に評価されるため、その example で使われなくても
DB INSERT が走る。

- example 内で `x` を一切参照していない場合は削除候補
- 一部の example でしか使っていない場合は `let` (lazy) に変更し、必要な example で明示的に参照
- 必ず使うが永続化不要な場合は `let!(:x) { build_stubbed(:foo) }`

### Step 4: `create_list` の置換

`create_list(:foo, 100)` は INSERT を 100 回。テスト対象が件数だけ気にする
(pagination, count, presenter での順序) なら `build_stubbed_list` で 100 倍以上速くなることが多い。

### Step 5: 変更を適用し、必ずテストを実行する

t_wada の TDD 手順に従う:

1. 置換前: 該当 spec が green であることを確認 (`bundle exec rspec path/to/spec.rb`)
2. ファクトリ呼び出しを 1 ヶ所だけ置き換える
3. 同じテストを実行し green を維持できているか確認
4. green なら次の置換へ。red なら `create` に戻す (Step 2 の判定で見落としがあったということ)
5. 1 ファイル全体が終わったら、関連する shared_examples / shared_context も再走

`time bundle exec rspec path/to/spec.rb` で前後の wall-clock を計測し、PR description に
記録するとレビューが通りやすい。

---

## 3. 安全側に倒すヒューリスティック

判定に確信が持てないときは、1 段階だけ弱めることを推奨する。

- `create` から `build` ならリスクは小さい (DB INSERT が消えるだけで API は変わらない)
- `build_stubbed` への直接ジャンプは、save 系コールバック依存を見落としやすい

最終ゴールが `build_stubbed` でも、初回 PR は `create` から `build` だけにとどめ、
2 周目で `build` から `build_stubbed` を試すのが堅い。

```mermaid
flowchart LR
    A[create] -->|低リスク| B[build]
    B -->|要確認| C[build_stubbed]
    A -.->|スキップ非推奨| C
```

---

## 4. やってはいけないこと

- spec を読まずに `s/create/build_stubbed/g` で一括置換しない (ほぼ必ず壊れる)
- `create` を残したまま `build_stubbed` の関連を `belongs_to` に渡さない (`parent_id` が偽の高い値で、子側 `create` 時に FK 違反)
- `build_stubbed` したオブジェクトを `expect { subject }.to change(Model, :count)` のテストで使わない (count は変わらない)
- Feature spec / System spec で `build_stubbed` を使わない (ブラウザ越しに DB を見るので必ず `create`)
- factory の trait に `after(:create)` がある場合、その副作用が消えることを認識せず置換しない
- コメントに「PR #xxx のレビューで指摘された」などレビュー履歴は書かない (コードはレビューのメモ帳ではない)

---

## 5. 出力フォーマット

このスキルでの作業が終わったら、ユーザに以下の形式で報告する。

```
変更したファクトリ呼び出し: N 箇所
  create -> build_stubbed: a 箇所
  create -> build:         b 箇所
  let! -> let:             c 箇所

テスト実行時間:
  before: XX.XX 秒
  after:  YY.YY 秒  (-ZZ%)

判定保留 (要レビュー):
  - spec/foo_spec.rb:42  create(:bar) — after_commit で audit log を発火しているが、
    テストはそれを assert していないので削っても良いか確認したい
```

---

## 参照

詳細な判断材料が必要なときは以下を参照する。

- `references/decision-tree.md` — 完全な意思決定フローチャート
- `references/pitfalls.md` — 実際に踏まれがちな罠と検出パターン
- `references/examples.md` — Before/After のコード例
