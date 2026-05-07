# Generics in TypeScript - Write Once, Use With Any Type

 Introduction

When you build real applications, you often write the same kind of function or component for different data types. A function that returns the first item of an array. A box that holds some value. A function that fetches something from an API.

You have two bad options:

1. Copy-paste the function for each type. Repetitive and easy to break.
2. Use any and lose all type safety.

There's a third, better option: Generics. Generics let you write one flexible function or component that works with any type - and still keeps full type safety. In this blog, we'll see what generics are, why they matter, and how to use them in real code.


 The Problem Without Generics

Let's start with a simple function - return the first item of an array.

The naive approach with any:

```ts
function firstItem(arr: any[]): any {
  return arr[0];
}

const name = firstItem(["Sam", "Alex"]);
name.toUpperCase(); // works, but TypeScript doesn't know it's a string
name.foo.bar();     // also "works" - and crashes at runtime
```

You lost all your type info. TypeScript can't help you anymore. You may as well be writing plain JavaScript.

The other "solution" is to write the function multiple times:

```ts
function firstString(arr: string[]): string { return arr[0]; }
function firstNumber(arr: number[]): number { return arr[0]; }
function firstUser(arr: User[]): User { return arr[0]; }
```

Same logic, copy-pasted three times. If you ever change the logic, you have to update it everywhere. Not great.


 # Enter Generics

A generic is a placeholder for a type. You write it inside angle brackets, usually as `<T>` (T for "Type", but you can name it anything).

```ts
function firstItem<T>(arr: T[]): T {
  return arr[0];
}
```

Read it like this:

>"This function works with some type 'T'. It takes an array of 'T' and returns one 'T'.

'T' is not a real type - it's a label. TypeScript fills it in based on what you pass in.

---

 How TypeScript Figures Out the Type

You don't need to tell TypeScript what 'T' is. It infers it for you.

```ts
const name = firstItem(["Sam", "Alex"]);
// T = string → name is string 

const score = firstItem([10, 20, 30]);
// T = number → score is number 

const flag = firstItem([true, false]);
// T = boolean → flag is boolean 
```

Same function. Different types. Full type safety on every call.

```ts
name.toUpperCase();   // TypeScript knows it's a string
score.toFixed(2);     // TypeScript knows it's a number
flag.toUpperCase();   // Error - booleans don't have toUpperCase
```

Compare this to any: with generics, TypeScript still protects you. With any, it can't.


 Generics in Interfaces and Types

Generics aren't just for functions. They work with interfaces and types too.

```ts
interface Box<T> {
  value: T;
}

const stringBox: Box<string> = { value: "hello" };
const numberBox: Box<number> = { value: 42 };
const userBox:   Box<{ id: number }> = { value: { id: 1 } };
```

Same Box shape. Different contents. Each box keeps its own type.

This is how libraries build reusable structures. For example, Array<T>, Promise<T>, Map<K, V>- all use generics behind the scenes.

---

 Adding Rules with extends

Sometimes you don't want to acceptan type - you want to accept any type that has certain properties. Use extends to add a rule.

```ts
function getId<T extends { id: number }>(item: T): number {
  return item.id;
}

getId({ id: 1, name: "Sam" });   // 
getId({ id: 99 });               // 
getId({ name: "Sam" });          // Error - no id field
```

Now the function only accepts objects that have an `id`. It's still flexible - but with a guardrail.

---

 A Real Example: A Reusable API Fetcher

Here's a small but realistic generic function:

```ts
async function fetchData<T>(url: string): Promise<T> {
  const response = await fetch(url);
  return response.json();
}

// Tell it what shape the data is:
const user = await fetchData<{ id: number; name: string }>("/api/user");
console.log(user.name); // TypeScript knows the shape

const todos = await fetchData<{ title: string }[]>("/api/todos");
todos.forEach(t => console.log(t.title)); // safe
```

One function. Works foran endpoint. Each call gets the correct, fully-typed result.

This is the real power of generics - you build one tool, and the type system adapts every time you use it.


 Conclusion

Generics solve a very common problem: writing reusable code without giving up type safety.

Quick recap:

- <T> is a placeholder for a type that gets filled in when the function is called.
- TypeScript infers 'T' from the value you pass - you usually don't need to write it.
- Generics work in functions, interfaces, and types - not just functions.
- Use extends to add rules when you need them.

The simple rule:

Same logic, different types? Reach for a generic.

Think of a generic like a mold. The mold doesn't care what you pour in - chocolate, jelly, concrete. But whatever you pour, it remembers the shape and stays consistent. That's exactly what generics do for your TypeScript code: write it once, use it for everything, and stay fully type-safe.