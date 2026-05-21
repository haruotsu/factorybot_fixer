# 実際に踏まれがちな罠

`create` から `build` / `build_stubbed` への置換で **テストが green のまま壊れる** ケースと、
それを事前に検出するパターンを並べる。

## 1. `after_commit` / `after_create_commit` の沈黙の喪失

最も多い破壊パターン。

```ruby
class Post < ApplicationRecord
  after_create_commit :enqueue_search_indexing

  private
  def enqueue_search_indexing
    SearchIndexJob.perform_later(self)
  end
end

# spec
it "投稿時に検索インデックスがキューに積まれる" do
  expect { create(:post) }.to have_enqueued_job(SearchIndexJob)
end
```

ここで `create` を `build_stubbed` にすると、`have_enqueued_job` の matcher は
「キューが空」を見てしまうが、`expect { build_stubbed(:post) }.to have_enqueued_job(...)` は
そもそもジョブが積まれずに失敗する… **だけならまだ良い**。問題は、

```ruby
let(:post) { create(:post) }

it "投稿一覧で表示される" do
  visit posts_path
  expect(page).to have_content(post.title)
end
```

こちらを `build_stubbed` に置換すると、検索インデックスを介して表示する画面なら
インデックスが作られず、テストは「表示されない」で fail。
**逆に DB を直接読む画面なら、`build_stubbed` の偽 ID + 永続化なしで「DB に行が無い」ので fail**。

**検出パターン**:

```bash
# 該当モデルの after_*_commit / after_create / after_save コールバックを列挙
rg -n 'after_(commit|create|save|update|create_commit|save_commit|update_commit)' app/models/post.rb

# trait 内の after(:create) も列挙
rg -n 'after\(:create\)' spec/factories/
```

これらが存在し、かつテストが副作用を assert していたら **`create` を維持**。

## 2. `build_stubbed` の偽 ID が外部に漏れる

```ruby
class User < ApplicationRecord
  def avatar_path
    "users/#{id}/avatar.png"
  end
end

it "アバターパスは ID を含む" do
  user = build_stubbed(:user)
  expect(user.avatar_path).to eq("users/123/avatar.png")  # 1000+ の偽 ID
end
```

`build_stubbed` の ID は実行ごとに変わる高い数値（典型的には 1000+ 連番）。
ID の値そのものを assert しているテストは壊れる。

**回避**:

```ruby
user = build_stubbed(:user, id: 42)  # 明示的に注入
expect(user.avatar_path).to eq("users/42/avatar.png")
```

## 3. `build_stubbed` を ActiveRecord クエリに渡す

```ruby
let(:user) { build_stubbed(:user) }

it "ユーザの最新投稿を取得" do
  Post.where(user_id: user.id).order(created_at: :desc).first
  # user.id は偽 ID。DB に user 行は無い。posts も無い。
  # よって nil が返る。テストは nil を期待していなければ fail。
end
```

`build_stubbed` のオブジェクトを **被テストコードが SQL に渡すと、DB は何も知らない**。
これは判定フロー Q2 で弾くべきケース。

## 4. `let!` + `build_stubbed` の事故

```ruby
let!(:user) { build_stubbed(:user) }
```

`let!` は eager 評価。`build_stubbed` 自体は安いが、`let!` の意図は通常
「DB に行を作っておきたい」なので、`build_stubbed` にすると **DB に何も無いまま
example が走る**。

もし example が `User.count` や `User.find` を呼ぶ箇所があれば fail する。
`let!` で書いている時点で永続化が必要と判断している可能性が高いので、
   原則 `let!` の中身を `build_stubbed` にしてはいけない。`let!` ごと `let` に変えるか、
   `let!` を維持して `create` のままにする。

## 5. `validates_uniqueness_of` の DB 走査

```ruby
class User < ApplicationRecord
  validates :email, uniqueness: true
end

it "メールアドレスは一意" do
  create(:user, email: "a@example.com")
  duplicate = build(:user, email: "a@example.com")
  expect(duplicate).not_to be_valid
end
```

最初の `create` を `build_stubbed` にすると、`duplicate.valid?` は DB に同じ行が無いので
`true` を返してしまい、`not_to be_valid` が fail。

`validates_uniqueness_of` は **DB に対する SELECT を発行する** バリデーション。
このタイプの spec では `create` 必須。

## 6. `has_many` の `<<` / `build` メソッド

```ruby
let(:user) { build_stubbed(:user) }

it "投稿を追加できる" do
  user.posts.create!(title: "hello")
  # ArgumentError: Cannot persist association on build_stubbed parent
  #   (Rails のバージョンによってはサイレントに DB INSERT し、user_id が偽 ID)
end
```

`has_many` 経由の `create!` / `build` は、親の `id` を使って子をぶら下げる。
`build_stubbed` の偽 ID で INSERT すると、後段で `User.find(user.id)` を呼ぶと
`ActiveRecord::RecordNotFound`。

## 7. Factory の trait に隠れた `after(:create)`

```ruby
# spec/factories/posts.rb
FactoryBot.define do
  factory :post do
    title { "default" }

    trait :with_tags do
      after(:create) do |post|
        post.tags << create(:tag)
      end
    end
  end
end

# spec
let(:post) { create(:post, :with_tags) }

it "タグを持つ" do
  expect(post.tags).not_to be_empty
end
```

`create(:post, :with_tags)` を `build_stubbed(:post, :with_tags)` にすると、
`after(:create)` ブロックが走らず `post.tags` は空。テスト fail。

**検出**:

```bash
# 対象 factory に after(:create) / after(:build) / after(:stub) があるか
rg -n 'after\(:(create|build|stub)\)' spec/factories/
```

`after(:build)` は `build` / `build_stubbed` / `create` すべてで走る（build フェーズが共通）。
`after(:create)` は `create` のときだけ。
`after(:stub)` は `build_stubbed` のときだけ。

trait に `after(:create)` がある場合、置換前に「その副作用がテストの assertion に必要か」
を確認する。

## 8. polymorphic `belongs_to` + build_stubbed

```ruby
class Comment < ApplicationRecord
  belongs_to :commentable, polymorphic: true
end

let(:post) { build_stubbed(:post) }
let(:comment) { build_stubbed(:comment, commentable: post) }
```

`comment.commentable_id` には post の偽 ID、`comment.commentable_type` には `"Post"` が入る。
`comment.commentable` を呼ぶと **DB を見に行こうとして** `ActiveRecord::RecordNotFound`。

逆参照 (`comment.commentable`) を被テストコードが触らないなら問題ない。
触るなら `create` 必須。

## 9. Feature spec / System spec での `build_stubbed`

Capybara / System spec はブラウザ越しに Rails アプリにアクセスするので、
DB の実テーブルしか見ない。`build_stubbed` の擬似オブジェクトは **絶対に見えない**。

```ruby
# NG
scenario "ユーザがログインできる" do
  user = build_stubbed(:user, password: "secret")
  visit login_path
  fill_in :email, with: user.email
  fill_in :password, with: "secret"
  click_button "Login"
  expect(page).to have_content("Welcome")
  # DB に user は無いので、認証が通らず fail
end
```

Feature / System spec のセットアップは原則 `create`。`build_stubbed` は使わない。
（高速化したいなら、機能テストの数自体を減らして単体テストに寄せるのが正解。）

## 10. `update_columns` / `update_all` のような callback バイパス系

```ruby
let(:user) { create(:user, role: "admin") }

it "admin を読者に降格" do
  user.update_columns(role: "reader")  # validation も callback もスキップする
  expect(user.reload.role).to eq("reader")
end
```

`update_columns` は DB に直接 UPDATE を投げる。`build_stubbed` ではそもそも
DB に行が無いので 0 行 update。fail。

`update_columns` / `update_all` / `delete_all` / SQL の `execute` を含む spec は
すべて `create` 必須。

```bash
# 検出
rg -n 'update_columns?|update_all|delete_all|connection\.execute' spec/
```

## 11. transaction / `with_lock` / `pessimistic_lock`

トランザクション境界の振る舞いや、`SELECT ... FOR UPDATE` を検証する spec は
当然 DB が必要。`create` 一択。

## まとめ: 置換前チェックリスト

1. 該当モデルの `after_(create|save|update|commit)` を grep
2. 該当 factory の trait の `after(:create)` を grep
3. 被テストコードに `Model.where|find|count` 系を grep
4. spec 内に `.reload|.save|.update|.destroy|update_columns|update_all` を grep
5. `validates :_, uniqueness:` を grep
6. Feature / System spec かどうか確認（`rails_helper` の `type: :feature` / `:system`）
7. `let!` を `build_stubbed` にしようとしていないか確認

これらすべて clean なら `build_stubbed` 化して安全。
