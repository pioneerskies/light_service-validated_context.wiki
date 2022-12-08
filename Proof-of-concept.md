## What should a validator do?

- formal data validation
- check mandatory/optional data
- defaulting
- coercion

In some scenarios I'd add

- filtering unwanted data

## What does light-service do so far?

### Check for mandatory data

```ruby
class FooAction
  extend LightService::Action
  expects :baz
  promises :bar

  executed do |context|
    context.bar = context.baz + 2
  end
end
```

`expects` macro checks for data presence (in *context* object) before the action is executed

`promises` macro checks for data presence (in *context* object) after the action is executed

### Defaulting

```ruby
class SendSMS
  extend LightService::Action

  expects :allow_failure, default: true
  
  # [...]
```

In the above example a static default value would be set if `:allow_failure` would be `nil` in *context* before the action is executed.

Defaults are not supported on `promises` macro

LS also support defaulting to a calculated value by passing a `Proc` as default value

```ruby
class SendSMS
  extend LightService::Action

  expects :user
  expects :allow_failure, default: ->(ctx) { !ctx[:user].admin? }
  
  # [...]
```

I'm personally not convinced at all about the fact that the *context* is passed as a param inside the `Proc`, tho. This enable the implementor to leak logic completely out of validation responsibility.

To my knowledge and experience the *scope* of a validator is limited to the single datum it is validating. Datum is a **value**, not the outcome of arbitrary business logic leaked into the `Proc` without any sort of control of origin, any sort of contract nor any sort of direct injection.

As far as I'm concerned this is a design bug.

Setting a value in *context* by running a declaratively known business logic based on the state and on object's interface assumption **is the role of an `Action`**, not a role of a validator. Sticking with the above example, `allow_failure` **has to be a param** and the validator's responsibility is to set a default, formally correct, value.

This is, to me, even more true given the fact that the `Action` **cannot be acknowledged about what `:user` actually is**. It could be literally anything from the scoped perspective the action has. All but `nil`, given the previous `aspects`.

Given this assumption I'm **quite** convinced that the `Proc` should be a [pure function](https://en.wikipedia.org/wiki/Pure_function).

## What alternative takes have been taken

I've lurked [LS's network graph](https://github.com/adomokos/light-service/network) in search of forks implementing some kind of validation. This is a non-comprehensive list of interesting takes I've found eventually with some personal notes

### Rail's `ActiveModel::Validations`

https://github.com/ni3t/light-service/commit/db06e4cd610b6b210ea2cd3b3efc81dcc8479fa5

- Rails only. Maybe AaronLasseigne/active_interaction would've been a more natural choice?
- also depends on ActiveSupport. Most people disagree to have ruby completely cluttered by AS when not using Rails
- `ActiveModel::Validations` lacks of
  - coercion
  - default
  - fallback
  - type check
- previous point should be true, excluding the use of custom validators. Validation based on custom validator is out of the scope of my research and moreover could be equally achieved with a hundred of different patterns/implementations

### New `allows` macro

https://github.com/metalelf0/light-service/commit/984d078927315d2e28bf20f673645c02c220b2c0

- it's a completely new macro just to set a default
- not enough expressive interface
- I think this was overwhelmed/covered by successive LS's `default` official implementation

## Fail vs. Raise

AFAIK LS's validation flow works by raising an exception when a validation fails. As long as I try to study patterns involving the use of "actions" (every pattern name those things its way, obviously) I find that in a lot of case is not desirable to blow up on exception, but to fail the "action" and bring back the exception error as message in the outcome.

## Why not self-sufficient code?

I'm 100% fan of zero-dependencies gems. Nevertheless validation is a heavily known, used, defined, stand-alone pattern. There's a boundary, in my brain at least, between controlled dependencies and reinventing the wheel making it more squared than others already have done.

If an advanced, maintained, solid functionality is brought by an external dependency and it is enclosed into a separated *plug-in*, then I'm totally happy with that.