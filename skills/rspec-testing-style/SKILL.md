---
name: rspec-testing-style
description: RSpec testing conventions for Ruby projects. Use when writing, reviewing, or refactoring RSpec tests, spec files, or _spec.rb files. Enforces flat structure, explicit setup, and readable test bodies.
disable-model-invocation: false
user-invocable: true
---

# RSpec Testing Style

**Core principle: Tests should be verbose about their subject, not about the plumbing around them.**

Follow these 8 rules when writing or reviewing RSpec tests.

## Rules

### 1. Flat structure — prefer `specify` over nested `context`/`it`

Use `specify "descriptive name" do ... end` blocks at the top level of `RSpec.describe`. Avoid deep nesting of `context` and `it` blocks. Each `specify` should read as a self-contained scenario.

### 2. Explicit setup in each test body

The reader must understand the test without scrolling to `let`, `before`, or shared contexts. Inline everything the test depends on.

### 3. Inline the method call — no `subject`, no `described_class`

Call the actual class and method with its arguments directly in every test. The reader should see exactly what is being tested at a glance.

### 4. Scoped assertions

Assert on the specific object the test created or modified. Never assert on `Model.all`, `Model.count`, or `Model.last` when you can assert on the exact record.

### 5. Minimize shared state — `let` goes at the bottom

If you must use `let` for shared factory calls, place all `let` declarations at the **bottom** of the `describe` block, after the `specify` blocks. Never override `let` in nested contexts.

### 6. Minimize FactoryBot/fixture abuse

Only `create` what the specific test needs. Do not build a shared world in `before(:each)` that most tests ignore.

### 7. One assertion theme per test

A single `specify` block should verify one scenario. Multiple `expect` calls are fine if they assert different facets of the same outcome.

### 8. Descriptive test names that communicate scenario + outcome

The `specify` string should describe the situation and what happens: `"student can update their own address"`, not `"it works"`.

## Examples

### Bad — nested contexts, hidden setup, `subject`/`described_class`

```ruby
RSpec.describe Api::Students::Update do
  let(:user) { create(:user) }
  let(:params) { { last_name: "something" } }
  subject(:result) { described_class.call(current_user: user, params: params) }

  context "when user is a student" do
    it { is_expected.to be_success }
  end

  context "when user is teacher" do
    let(:user) { create(:user, :teacher) }
    it { is_expected.to be_failure }
  end

  describe "checking Address update" do
    let(:new_zip_code) { Faker::Address.zip_code }
    before { params[:zip_code] = new_zip_code }

    context "when user has address and want to change something in their address" do
      let!(:address) { create(:address, owner: user) }

      it "will succeed" do
        expect(result.success?).to eq(true)
        expect(address.reload.zip_code).to eq(new_zip_code)
      end
    end

    context "when user has not have any address and want to change something in their address" do
      let(:new_zip_code) { Faker::Address.zip_code }
      before { params[:zip_code] = new_zip_code }
      it { is_expected.to be_success }
      it "create address with given params" do
        expect { result }.to change(Address.all, :count).from(0).to(1)
        expect(Address.last.zip_code).to eq(new_zip_code)
        expect(user.address).to eq(Address.last)
      end
    end
  end

  describe "checking parent update" do
    let(:parent_first_name) { Faker::Name.female_first_name }
    let(:params) { { parent: { first_name: parent_first_name } } }

    context "when user has parent and want to change something" do
      let(:parent) { create(:parent) }
      let(:user) { create(:user, profession: student) }
      let(:student) { create(:student, parent: parent) }

      it { is_expected.to be_success }
      it "will succeed" do
        result
        expect(parent.reload.first_name).to eq(parent_first_name)
      end
    end

    context "when user has not have any parent and want to change something in their parent" do
      it { is_expected.to be_success }
      it "will create parent with given params" do
        expect { result }.to change(Parent.all, :count).from(0).to(1)
        expect(Parent.last.reload.first_name).to eq(parent_first_name)
        expect(user.profession.parent).to eq(Parent.last)
      end
    end
  end
end
```

**Problems:** `subject`/`described_class` hide the call. Nested `context` + `let` overrides force mental stack. `params` mutated via `before`. Assertions on `Address.all` and `Parent.all`.

### Good — flat `specify` blocks, explicit calls, `let` at the bottom

```ruby
RSpec.describe Api::Students::Update do
  specify "student can update their last name" do
    expect(Api::Students::Update.call(current_user: user, params: { last_name: "something" })).to be_success
  end

  specify "teacher cannot update student data" do
    expect(Api::Students::Update.call(current_user: teacher, params: { last_name: "something" })).to be_failure
  end

  specify "updates existing address when user already has one" do
    address = create(:address, owner: user)

    result = Api::Students::Update.call(current_user: user, params: { last_name: "something", zip_code: new_zip_code })

    expect(result.success?).to eq(true)
    expect(address.reload.zip_code).to eq(new_zip_code)
  end

  specify "creates address when user does not have one" do
    expect {
      Api::Students::Update.call(current_user: user, params: { last_name: "something", zip_code: new_zip_code })
    }.to change { user.reload.address }.from(nil)

    expect(user.address.zip_code).to eq(new_zip_code)
  end

  specify "updates existing parent record" do
    user = create(:user, profession: create(:student, parent: parent))

    result = Api::Students::Update.call(current_user: user, params: { parent: { first_name: parent_first_name } })

    expect(result).to be_success
    expect(parent.reload.first_name).to eq(parent_first_name)
  end

  specify "creates parent when user does not have one" do
    user = create(:user, profession: create(:student))

    expect {
      Api::Students::Update.call(current_user: user, params: { parent: { first_name: parent_first_name } })
    }.to change { user.profession.reload.parent }.from(nil)

    expect(user.profession.parent.first_name).to eq(parent_first_name)
  end

  let(:user) { create(:user) }
  let(:teacher) { create(:user, :teacher) }
  let(:parent) { create(:parent) }
  let(:new_zip_code) { Faker::Address.zip_code }
  let(:parent_first_name) { Faker::Name.female_first_name }
end
```

**Why this is better:**
- Every `specify` reads top-to-bottom without jumping anywhere
- The service call with its arguments is visible in every test
- No `subject`, no `described_class`, no `before` mutation
- Assertions target the specific record, not `Model.all` or `Model.last`
- `let` declarations are grouped at the bottom, used only for shared factories
