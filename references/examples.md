# Before / After のコード例

判定フローを実コードに適用したときの典型例。
コメントで「どの質問で判定したか」を明示している。

---

## 例 1: Serializer の spec — フル置換可能

シリアライザ単体のテスト。被テストコードは `as_json` を呼ぶだけで DB を触らない。

```ruby
# Before
RSpec.describe UserSerializer do
  let(:user) { create(:user, name: "Alice", email: "a@example.com") }

  it "name と email を含む" do
    expect(UserSerializer.new(user).as_json)
      .to include("name" => "Alice", "email" => "a@example.com")
  end
end
```

判定:

- Q1 No (`.reload` などなし)
- Q2 No (シリアライザは DB を見ない)
- Q3 No (callback の副作用は無関係)
- Q4-Q7 すべて No

```ruby
# After
RSpec.describe UserSerializer do
  let(:user) { build_stubbed(:user, name: "Alice", email: "a@example.com") }

  it "name と email を含む" do
    expect(UserSerializer.new(user).as_json)
      .to include("name" => "Alice", "email" => "a@example.com")
  end
end
```

---

## 例 2: ユニーク制約のテスト — create 維持

```ruby
RSpec.describe User do
  describe "#email" do
    it "重複は invalid" do
      create(:user, email: "a@example.com")
      duplicate = build(:user, email: "a@example.com")
      expect(duplicate).not_to be_valid
    end
  end
end
```

判定:

- Q4 Yes (`validates :email, uniqueness: true` は DB を SELECT する)

`create` を維持。これは変えてはいけない例。

---

## 例 3: counter cache のテスト — create 維持

```ruby
class User < ApplicationRecord
  has_many :posts, counter_cache: true
end

RSpec.describe Post do
  it "投稿すると user.posts_count が増える" do
    user = create(:user)
    expect { create(:post, user: user) }.to change { user.reload.posts_count }.by(1)
  end
end
```

判定:

- Q1 Yes (`user.reload` を呼んでいる)
- Q3 Yes (`after_create` 系の counter cache 更新を見ている)

`create` を維持。

---

## 例 4: let! を let + build_stubbed に書き換え

```ruby
# Before
RSpec.describe DashboardPresenter do
  let!(:user)      { create(:user, name: "Alice") }
  let!(:other)     { create(:user, name: "Bob") }  # 一度も参照されていない
  let!(:posts)     { create_list(:post, 5, user: user) }

  it "ユーザの投稿数を返す" do
    expect(DashboardPresenter.new(user).post_count).to eq(5)
  end
end
```

`other` は参照されないので無駄。
`DashboardPresenter#post_count` の実装が `user.posts.size` だとすると、posts は in-memory に
ぶら下がっていれば良い。

判定:

- `other` は完全に未使用なので削除
- `user` は Q1-Q7 すべて No なので `build_stubbed`
- `posts` は `user.posts.size` で参照されるが SQL クエリではなく association の配列を見るだけなので `build_stubbed_list`

```ruby
# After
RSpec.describe DashboardPresenter do
  let(:user)  { build_stubbed(:user, name: "Alice") }
  let(:posts) { build_stubbed_list(:post, 5, user: user) }

  before { user.posts = posts }  # in-memory association をセット

  it "ユーザの投稿数を返す" do
    expect(DashboardPresenter.new(user).post_count).to eq(5)
  end
end
```

ただし `user.posts.size` ではなく `user.posts.count` (SQL `COUNT(*)`) を呼んでいたら
判定 Q2 Yes で `create` 必須になる。被テストコードの実装を必ず読む。

---

## 例 5: Policy (Pundit) の spec — build_stubbed が最適

```ruby
# Before
RSpec.describe PostPolicy do
  let(:author) { create(:user) }
  let(:other)  { create(:user) }
  let(:post)   { create(:post, user: author) }

  it "著者は編集可能" do
    expect(PostPolicy.new(author, post).update?).to be(true)
  end

  it "他人は編集不可" do
    expect(PostPolicy.new(other, post).update?).to be(false)
  end
end
```

Policy はだいたい `record.user_id == user.id` のような属性比較しかしない。

判定:

- Q1-Q7 すべて No
- Q8 注意: `build_stubbed` の偽 ID は実行ごとにユニークなので `author.id == post.user_id` は通る (FactoryBot は association strategy 継承で同じインスタンスを使うため)

```ruby
# After
RSpec.describe PostPolicy do
  let(:author) { build_stubbed(:user) }
  let(:other)  { build_stubbed(:user) }
  let(:post)   { build_stubbed(:post, user: author) }

  it "著者は編集可能" do
    expect(PostPolicy.new(author, post).update?).to be(true)
  end

  it "他人は編集不可" do
    expect(PostPolicy.new(other, post).update?).to be(false)
  end
end
```

Policy spec はこのパターンが多く、置換効果が大きい。

---

## 例 6: System spec — 置換しない

```ruby
RSpec.describe "ログイン", type: :system do
  let(:user) { create(:user, password: "secret") }

  scenario "正しいパスワードでログインできる" do
    visit login_path
    fill_in :email, with: user.email
    fill_in :password, with: "secret"
    click_button "Login"
    expect(page).to have_content("Welcome, #{user.name}")
  end
end
```

判定:

- System spec はブラウザ越しに DB を見るので `create` 必須

そもそも System spec を高速化したい場合は、`build_stubbed` への置換ではなく
「System spec の数を減らして単体テストに寄せる」のが正攻法。

---

## 例 7: trait の `after(:create)` に注意

```ruby
# spec/factories/posts.rb
FactoryBot.define do
  factory :post do
    title { "default" }

    trait :with_comments do
      after(:create) do |post|
        create_list(:comment, 3, post: post)
      end
    end
  end
end

# spec
RSpec.describe Post do
  let(:post) { create(:post, :with_comments) }

  it "コメントを 3 つ持つ" do
    expect(post.comments.size).to eq(3)
  end
end
```

`create` を `build_stubbed` にすると `after(:create)` が走らず `post.comments` は空。

判定:

- factory の `after(:create)` の副作用がテストに使われているので `create` 維持

回避策として trait 自体を書き換える方法もある。

```ruby
# spec/factories/posts.rb
trait :with_comments do
  transient do
    comments_count { 3 }
  end

  after(:build) do |post, evaluator|
    post.comments = build_stubbed_list(:comment, evaluator.comments_count, post: post)
  end
end
```

`after(:build)` は `build` / `build_stubbed` / `create` すべてで走るので、
これで `build_stubbed(:post, :with_comments)` も期待通り動く。

ただしこの変更は factory の共有資産なので、他の spec への影響を必ず確認する。

---

## 例 8: create_list の大量呼び出し

```ruby
# Before
RSpec.describe PostsPresenter do
  let!(:posts) { create_list(:post, 100) }  # 100 回 INSERT

  it "新着順で並ぶ" do
    expect(PostsPresenter.new.recent.first.id).to eq(posts.last.id)
  end
end
```

`PostsPresenter#recent` の実装が `Post.order(created_at: :desc)` だと Q2 Yes で create 必須。

しかし `Post.all.sort_by(&:created_at).reverse` (in-memory) なら build_stubbed_list で十分。
被テストコードを必ず読む。

```ruby
# After (前提: Presenter が in-memory ソートをする実装の場合のみ)
RSpec.describe PostsPresenter do
  let(:posts) { build_stubbed_list(:post, 100) }

  before { allow(Post).to receive(:all).and_return(posts) }

  it "新着順で並ぶ" do
    expect(PostsPresenter.new.recent.first.id).to eq(posts.last.id)
  end
end
```

`allow(...).to receive(:all)` を増やすのは妥協。本来はメソッド注入や DI で
解決するほうが望ましい。
