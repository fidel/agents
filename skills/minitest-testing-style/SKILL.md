---
name: minitest-testing-style
description: Minitest testing conventions for Ruby projects. Use when writing, reviewing, or refactoring minitest tests, test files, or _test.rb files. Enforces flat structure, explicit setup, and readable test bodies.
disable-model-invocation: false
user-invocable: true
---

# Minitest Testing Style

**Core principle: Tests should be verbose about their subject, not about the plumbing around them.**

Follow these 8 rules when writing or reviewing minitest tests.

## Rules

### 1. Flat structure — `test` blocks, no nesting

Use `test "descriptive name" do ... end` blocks. Minitest has no `context` nesting — keep it that way. Each test is self-contained.

### 2. Explicit setup in each test body

The reader must understand the test without scrolling to `setup`. Inline everything the test depends on.

### 3. Inline the method call — show the actual class and arguments

Call the actual class and method with its arguments directly in every test. No indirection through instance variables set in `setup`.

### 4. Scoped assertions

Assert on the specific object the test created or modified. Never assert on `Model.all`, `Model.count`, or `Model.last` when you can assert on the exact record.

### 5. Minimize shared state — keep `setup` minimal or absent

If you must use `setup`, limit it to truly shared infrastructure (database cleaning, config). Never put test-specific data in `setup`. Prefer local variables over `@instance_variables`.

### 6. Minimize FactoryBot/fixture abuse

Only create what the specific test needs. Do not build a shared world in `setup` that most tests ignore.

### 7. One assertion theme per test

A single `test` block should verify one scenario. Multiple assertions are fine if they assert different facets of the same outcome.

### 8. Descriptive test names that communicate scenario + outcome

The test string should describe the situation and what happens: `"student can update their own address"`, not `"test update"`.

## Examples

### Bad — bloated `setup`, shared mutable state, instance variables everywhere

```ruby
class Api::Students::UpdateTest < ActiveSupport::TestCase
  setup do
    @user = create(:user)
    @params = { last_name: "something" }
  end

  test "succeeds for student" do
    result = Api::Students::Update.call(current_user: @user, params: @params)
    assert result.success?
  end

  test "fails for teacher" do
    @user = create(:user, :teacher)
    result = Api::Students::Update.call(current_user: @user, params: @params)
    assert result.failure?
  end

  test "updates existing address" do
    @address = create(:address, owner: @user)
    @params[:zip_code] = Faker::Address.zip_code

    result = Api::Students::Update.call(current_user: @user, params: @params)

    assert result.success?
    assert_equal @params[:zip_code], @address.reload.zip_code
  end

  test "creates address when missing" do
    @params[:zip_code] = Faker::Address.zip_code

    assert_difference "Address.count", 1 do
      Api::Students::Update.call(current_user: @user, params: @params)
    end

    assert_equal @params[:zip_code], Address.last.zip_code
    assert_equal Address.last, @user.address
  end

  test "updates existing parent" do
    parent = create(:parent)
    student = create(:student, parent: parent)
    @user = create(:user, profession: student)
    first_name = Faker::Name.female_first_name

    result = Api::Students::Update.call(current_user: @user, params: { parent: { first_name: first_name } })

    assert result.success?
    assert_equal first_name, parent.reload.first_name
  end

  test "creates parent when missing" do
    first_name = Faker::Name.female_first_name

    assert_difference "Parent.count", 1 do
      Api::Students::Update.call(current_user: @user, params: { parent: { first_name: first_name } })
    end

    assert_equal first_name, Parent.last.first_name
    assert_equal Parent.last, @user.profession.parent
  end
end
```

**Problems:** `setup` creates `@user` and `@params` that get overridden in individual tests. `@params` hash is mutated. Assertions on `Address.count`, `Address.last`, `Parent.count`, `Parent.last` instead of specific records. Reader must mentally merge `setup` + test body.

### Good — self-contained tests, local variables, scoped assertions

```ruby
class Api::Students::UpdateTest < ActiveSupport::TestCase
  test "student can update their last name" do
    user = create(:user)

    result = Api::Students::Update.call(current_user: user, params: { last_name: "something" })

    assert result.success?
  end

  test "teacher cannot update student data" do
    teacher = create(:user, :teacher)

    result = Api::Students::Update.call(current_user: teacher, params: { last_name: "something" })

    assert result.failure?
  end

  test "updates existing address when user already has one" do
    user = create(:user)
    address = create(:address, owner: user)
    new_zip_code = Faker::Address.zip_code

    result = Api::Students::Update.call(current_user: user, params: { last_name: "something", zip_code: new_zip_code })

    assert result.success?
    assert_equal new_zip_code, address.reload.zip_code
  end

  test "creates address when user does not have one" do
    user = create(:user)
    new_zip_code = Faker::Address.zip_code

    Api::Students::Update.call(current_user: user, params: { last_name: "something", zip_code: new_zip_code })

    assert_not_nil user.reload.address
    assert_equal new_zip_code, user.address.zip_code
  end

  test "updates existing parent record" do
    parent = create(:parent)
    user = create(:user, profession: create(:student, parent: parent))
    first_name = Faker::Name.female_first_name

    result = Api::Students::Update.call(current_user: user, params: { parent: { first_name: first_name } })

    assert result.success?
    assert_equal first_name, parent.reload.first_name
  end

  test "creates parent when user does not have one" do
    user = create(:user, profession: create(:student))
    first_name = Faker::Name.female_first_name

    Api::Students::Update.call(current_user: user, params: { parent: { first_name: first_name } })

    assert_not_nil user.profession.reload.parent
    assert_equal first_name, user.profession.parent.first_name
  end
end
```

**Why this is better:**
- Every test reads top-to-bottom without jumping to `setup`
- The service call with its arguments is visible in every test
- No `@instance_variables` from `setup` — local variables make data flow obvious
- No `@params` hash mutated across tests
- Assertions target the specific record (`address.reload`, `user.address`), not `Model.last`
- No `setup` block at all — each test creates exactly what it needs
