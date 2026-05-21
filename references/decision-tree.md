# 意思決定フローチャート (詳細版)

SKILL.md の Step 2 の質問群を、より細かい分岐で表現したもの。
spec を読みながら頭から順に評価し、最初に Yes が出た枝で確定する。

## メインフロー

```mermaid
flowchart TD
    START([create のオブジェクトを 1 つ選ぶ]) --> Q1

    Q1{"Q1: そのオブジェクトに対し<br/>.reload / .save / .save! /<br/>.update / .update! / .destroy /<br/>.destroy! / .touch を呼ぶか"}
    Q1 -->|Yes| KEEP1[create を維持]
    Q1 -->|No| Q2

    Q2{"Q2: 被テストコードが<br/>そのモデルに SQL を発行するか<br/>Foo.where / find / count /<br/>exists / includes(...).where"}
    Q2 -->|Yes| KEEP2[create を維持]
    Q2 -->|No| Q3

    Q3{"Q3: モデルの after_create /<br/>after_save / after_commit /<br/>after_create_commit などの<br/>副作用をテストが assert するか"}
    Q3 -->|Yes| KEEP3[create を維持]
    Q3 -->|No, または別 spec で検証済み| Q4

    Q4{"Q4: validates_uniqueness_of<br/>や DB レベル制約 (FK / NOT NULL /<br/>CHECK) をこの spec が検証するか"}
    Q4 -->|Yes| KEEP4[create を維持]
    Q4 -->|No| Q5

    Q5{"Q5: has_many 関連経由で<br/>被テストコードがクエリするか<br/>例: user.posts.published.count"}
    Q5 -->|Yes| KEEP5[create を維持]
    Q5 -->|No| Q6

    Q6{"Q6: 別の create が<br/>このオブジェクトを belongs_to で<br/>参照していて、そちらが<br/>create のまま残るか"}
    Q6 -->|Yes| RECURSE[関連元も同時に格下げ<br/>できるか再帰判定]
    Q6 -->|No| Q7

    Q7{"Q7: before_validation /<br/>after_initialize が、テストが<br/>見ている属性 (自動採番 / UUID /<br/>デフォルト値) をセットするか"}
    Q7 -->|Yes| BUILD[build を採用]
    Q7 -->|No| Q8

    Q8{"Q8: build_stubbed の偽 ID<br/>(高い数値) が被テストコードに<br/>渡されて問題を起こすか<br/>例: ID を文字列化して外部 API"}
    Q8 -->|Yes| BUILD2["build を採用<br/>(.id は nil なので明示注入)"]
    Q8 -->|No| STUB[build_stubbed を採用]
```

## belongs_to のチェーン整合性

Rails 5 から `belongs_to` はデフォルトで required (`optional: false`)。
このため `build(:post)` で `post.user` が `build` された User を持つ場合、

- User が `build` でも `Post.valid?` は通る (`belongs_to` は `user.present?` を見る、`persisted?` ではない)
- `Post.save` を呼ぶと User も自動 save される。これは `create` 相当のコスト
- `build_stubbed(:post)` の `post.user` は `build_stubbed` された User なので偽 ID あり、`persisted?` true

なので `belongs_to` のチェーンは原則すべて同じレベルに揃える。

| 親 | 子 | 安全か | 備考 |
|---|---|---|---|
| `build_stubbed` | `build_stubbed` | 安全 | 推奨 |
| `build` | `build` | 安全 | callback 必要時 |
| `create` | `create` | 安全 | DB 必要時 |
| `create` | `build_stubbed` | 注意 | 偽 ID が DB と衝突する可能性 |
| `build_stubbed` | `create` | 危険 | 子の save で親も save しようとするが偽 ID と矛盾 |

FactoryBot の `association` マクロは、親ファクトリの strategy を引き継ぐ。
つまり子を `build_stubbed` で作ると親も `build_stubbed` される。
普通に書いていればこの整合性は自動で保たれる。
手動で `association :user, factory: :user, strategy: :create` のように strategy を
明示している場合だけ要注意。

```mermaid
flowchart TD
    P["Post (build_stubbed)"] -->|association| U1["User (build_stubbed)<br/>strategy 継承"]
    P2["Post (create)"] -->|association| U2["User (create)<br/>strategy 継承"]
    P3["Post (build_stubbed)"] -.->|strategy: :create を明示| U3["User (create)<br/>不整合のリスク"]
```

## let! / before / context の取り扱い

```ruby
let!(:user) { create(:user) }
```

これが describe ブロック直下にあると、その describe 配下のすべての example の前に毎回
INSERT が走る。example が 50 個あれば 50 回。`user` を一度も参照しない example でも
評価される。

確認手順:

1. `let!(:user)` の宣言を見つける
2. その describe ブロック内で `user` への参照を `rg` で全件列挙
3. 参照しない example が多いなら、lazy な `let` に変更し、必要な example で `user` を触る
4. すべての example が参照していて、かつ DB 永続化が不要なら `build_stubbed` に置換

```ruby
# Before
describe "..." do
  let!(:user) { create(:user) }  # 50 example すべてで INSERT

  it "は user を直接使わない" do
    expect(SomeService.call).to eq :ok
  end
end

# After
describe "..." do
  let(:user) { build_stubbed(:user) }  # lazy かつ DB 不要

  it "は user を直接使わない" do
    expect(SomeService.call).to eq :ok
  end
end
```
