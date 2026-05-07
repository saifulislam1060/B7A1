# Why any is a Trap and unknown is the Smart Choice in TypeScript

## Introduction

TypeScript exists for one main reason-to catch bugs before your code runs. It checks the types of your variables and warns you when something looks wrong.

But real apps deal with messy data: API responses, JSON files, user input. In those cases, you don't always know what type you'll receive. TypeScript gives you two options for these unknown values: any and unknown.

They look similar. They behave very differently. One quietly destroys your type safety. The other forces you to handle data the right way. In this blog, we'll look at why any is dangerous, why unknown is safer, and how a small concept called type narrowing ties it all together.

## What any Really Does

When you mark a value as any, you're telling TypeScript: "Don't check this. Trust me."

```ts
let data: any = "hello";

data.toUpperCase();   //no error
data.foo.bar.baz;     //no error?
data();               //no error
```

TypeScript stays silent. But the second and third lines will crash at runtime, because strings don't have a `.foo.bar.baz` property and you can't call a string like a function.

This is why developers call any a type safety hole. The whole point of TypeScript is to act like a safety net under your code. any cuts a hole through that net. The errors fall straight through and only show up when real users hit them.

If you fill your project with any, you've basically written plain JavaScript with extra steps.


## Why unknown is Safer

unknown also represents a value whose type you don't know yet. The difference is in how TypeScript treats it.

With unknown, TypeScript says: "Fine-but I won't let you do anything with this until you prove what it is."

```ts
let data: unknown = "hello";

data.toUpperCase(); //  Error: Object is of type 'unknown'
data.foo;           //  Error
data();             //  Error
```

This may feel annoying at first, but it's exactly the protection you want. You cannot accidentally call a method that doesn't exist or read a property that isn't there. TypeScript blocks every unsafe action until you check the value first.

So how do you actually use it? That's where type narrowing comes in.


## Type Narrowing-Proving What the Type Is

Type narrowing is a simple idea: when you check what a value is, TypeScript becomes smarter inside that check.

```ts
function handle(data: unknown) {
  if (typeof data === "string") {
    // Inside this block, TypeScript knows data is a string
    console.log(data.toUpperCase()); //works
  }

  if (typeof data === "number") {
    // Inside this block, TypeScript knows data is a number
    console.log(data.toFixed(2));   //works
  }
}
```

You started with unknown. You checked the type. TypeScript now trusts the value inside that if block. That's narrowing-you "narrowed" the type from "anything" down to something specific.

Common narrowing techniques:

```ts
typeof x === "string"     // for strings
typeof x === "number"     // for numbers
typeof x === "boolean"    // for booleans
Array.isArray(x)          // for arrays
x instanceof Date         // for class instances
x !== null                // to remove null from the type
```

You can also write your own type guard for complex objects:

```ts
function isUser(x: unknown): x is { id: number; name: string } {
  return (
    typeof x === "object" &&
    x !== null &&
    "id" in x &&
    "name" in x
  );
}

function greet(data: unknown) {
  if (isUser(data)) {
    console.log("Hello, " + data.name); //safe
  }
}
```

Now data is treated as a real user object inside the if, with full autocomplete and full type safety.

---

## A Real Example: API Responses

Imagine you fetch some JSON from an API. You don't really know what's coming back. The safe pattern is to type it as unknown first, then narrow it.

```ts
async function getUser(): Promise<void> {
  const response = await fetch("/api/user");
  const data: unknown = await response.json();

  if (
    typeof data === "object" &&
    data !== null &&
    "name" in data &&
    typeof (data as any).name === "string"
  ) {
    const user = data as { name: string };
    console.log("User:", user.name); //safe
  } else {
    console.error("Invalid response from API");
  }
}
```

If you had used any, a bad API response would silently break your app. With unknown, you're forced to validate first-which is exactly what good code should do.

---

## Conclusion

any and unknown look like twins, but they're opposites:

- any means "trust me"-TypeScript turns off the safety checks. It's a hole in your safety net.
- unknown means "prove it"-TypeScript blocks every unsafe action until you verify the type.

The bridge between unknown and useful code is type narrowing-checking what the value is so TypeScript knows it's safe to use.

The simple rule:

> Don't use any. Use unknown. Narrow it down with a check. Then use it.

This one habit will save you from real bugs, especially when your code talks to the outside world.