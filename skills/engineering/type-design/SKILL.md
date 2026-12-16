---
name: type-design
description: Design types that encode the domain and make illegal states unrepresentable. Use when modeling data, defining types or interfaces, adding a new entity, or reviewing code that types domain values as plain strings, numbers, or loose objects.
---

<!-- Based on "Types Are Worth the Typing" by Filip Sodić, NDC Oslo 2026: https://www.youtube.com/watch?v=Vhjo1myKaCk -->

# Type design

Design the types before the implementation. If you know something about the domain, the types should know it too.

## Rules

1. **Types first.** Model the domain in types, then write the code. Operations follow from the data.
2. **Lossless.** Every fact you know about a value goes into its type. Anything the type says, you can read back out.
3. **Illegal states unrepresentable.** Prefer a type that cannot hold a bad value over a runtime check or a test for it.
4. **Your domain only.** Model what your app reasons about. Don't model foreign domains (phone number structure, email syntax).

## Tools, in order

For each field, try these in order and stop at the first that fits:

1. **Precise built-in.** Use the language's type (`Date`, `URL`) instead of `string`.
2. **Union.** Finite set of values: `type Milk = "oat" | "soy" | "dairy"`.
3. **Nested type.** Group related properties into a named type. Use a discriminated union when variants have different fields.
4. **Branded type + smart constructor.** Infinite subset of a primitive that must not mix with others (email, phone, file path, ID).

```ts
// Nested + discriminated union: drip can't have shots, espresso can't have milk
type Coffee = { beans: "arabica" | "robusta" }
type Espresso = { coffee: Coffee; shots: 1 | 2 }
type EspressoDrink =
  | { kind: "espresso"; espresso: Espresso }
  | { kind: "cappuccino" | "latte"; espresso: Espresso; milk: Milk }
type Drip = { kind: "drip"; coffee: Coffee; milk?: Milk }
type Beverage = Drip | EspressoDrink
```

```ts
// Branded type: assignable to string, not to other brands
type Branded<T, B extends string> = T & { readonly __brand: B }
type Email = Branded<string, "Email">

// Smart constructor: the only way to get an Email
function parseEmail(input: string): Email | null {
  return isValidEmail(input) ? (input as Email) : null
}
```

Keep the brand cast inside the smart constructors (parse from input, read from a trusted source like the DB). Everywhere else, holding an `Email` proves it was validated.

## Checks

- A field typed `string` or `number` that has a known shape or finite set.
- A comment explaining a value's format. Move it into the type, then delete the comment.
- Tests or runtime guards for states the type could forbid.
- Optional fields that only make sense for one variant. Split into a discriminated union.
- Two different concepts sharing one primitive type. Brand them.

When a design choice is ambiguous (where a property belongs, union vs nested type), ask the user. Those questions are domain discovery, don't assume.
