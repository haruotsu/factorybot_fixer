# factorybot-fixer

Claude Code 用のスキル。FactoryBot で書かれた Ruby/Rails のテストを、
振る舞いを変えずに `create` / `build` / `build_stubbed` を使い分けて高速化する。

## このスキルの位置づけ

「とりあえず `create` で書いた spec」を、安全な範囲で最弱の戦略 (cheapest safe option) に
書き換えるための判定基準と手順を Claude に与える。

```mermaid
flowchart LR
    A["spec を開く"] --> B["create(:...) を抽出"]
    B --> C{"判定フロー<br/>(SKILL.md Step 2)"}
    C -->|"DB 永続化が必要"| D[create を維持]
    C -->|"callback だけ必要"| E[build]
    C -->|"属性だけ見る"| F[build_stubbed]
    D & E & F --> G["1 箇所ずつ置換 -> テスト実行"]
    G --> H["green なら次へ<br/>red なら戻す"]
```

## インストール

`~/.claude/skills/` 配下に置けば Claude Code から自動的にロードされる。

```bash
# シンボリックリンクで配置する場合
ln -s "$(pwd)" ~/.claude/skills/factorybot-fixer

# またはサブモジュールとして
cd ~/.claude/skills
git submodule add https://github.com/haruotsu/factorybot_fixer.git factorybot-fixer
```

`SKILL.md` の frontmatter に書かれた description を Claude が読み取り、
FactoryBot を含む spec の編集タスクで自動的に適用される。

## ファイル構成

- `SKILL.md` — スキル本体。Claude が最初に読むエントリポイント
- `references/decision-tree.md` — 完全な意思決定フローチャート
- `references/pitfalls.md` — 実際に踏まれがちな罠と検出パターン
- `references/examples.md` — Before/After のコード例

## 何ができないか

- spec の意味論を変えてしまう判断 (callback の副作用を assert しているかどうかなど) は
  プロダクトコードと spec の両方を読まないと決まらない。このスキルは判定基準を与えるが、
  最終判断は Claude (とユーザ) が下す
- Feature spec / System spec の高速化はカバー外。これらは原則 `create` 必須で、
  別アプローチ (テスト数の削減、並列実行など) が必要
- factory 定義自体のリファクタ (associations の整理、trait の整理) は別スキルの領域
