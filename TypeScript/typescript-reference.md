# TypeScript: A Practical Reference

For developers who already know JavaScript and basic OOP.

## Contents

1. [Introduction to TypeScript](#1-introduction-to-typescript)
2. [Basic Types](#2-basic-types)
3. [Special Types](#3-special-types)
4. [Union Types](#4-union-types)
5. [Tuple Types](#5-tuple-types)
6. [Functions](#6-functions)
7. [Classes in TypeScript](#7-classes-in-typescript)
8. [Interfaces](#8-interfaces)
9. [Type Aliases](#9-type-aliases)
10. [Generics](#10-generics)
11. [Enums](#11-enums)
12. [Utility Types](#12-utility-types)
13. [Type Assertions and DOM Manipulation](#13-type-assertions-and-dom-manipulation)
14. [Practical Application](#14-practical-application)

## How to read the examples

- Examples assume **strict mode** (`"strict": true`), which is the default from TypeScript 6.0.
- ❌ marks a mistake. The line above it is usually `// @ts-expect-error`. This comment tells the compiler "the next line **should** fail". Remove it to see the real error in your editor.
- Treat each code block as its own file. If your editor says `Cannot redeclare block-scoped variable`, add `export {};` to the file. This makes it a module with its own scope.

---

## 1. Introduction to TypeScript

### What is TypeScript?

TypeScript is JavaScript with a **type system** added on top. You write `.ts` files, the compiler checks them, and it produces plain `.js` that browsers and Node.js can run.

```ts
// ": number" is a type annotation. It exists only for the compiler.
function calculateTip(bill: number, percent: number): number {
  return bill * (percent / 100);
}

console.log(calculateTip(200, 10)); // 20
```

The compiled JavaScript is the same code with the types removed:

```js
function calculateTip(bill, percent) {
  return bill * (percent / 100);
}

console.log(calculateTip(200, 10));
```

> **Key idea:** types are erased at compile time. They cannot validate data while the program is running.

### Setting up

```bash
npm install -D typescript   # install in your project
npx tsc --version           # check the installed version
npx tsc --init              # create tsconfig.json
npx tsc                     # compile the project described by tsconfig.json
npx tsc --watch             # recompile on every save
```

### Why do we use TypeScript?

| Benefit | What it means in practice |
|---|---|
| Early error detection | Typos and wrong arguments show up while you type |
| Better autocomplete | The editor knows which properties and methods exist |
| Safer refactoring | Rename a property and every broken usage is reported |
| Self-documentation | A function signature says what it accepts and returns |
| Teamwork | Types act as a contract between people and modules |

```ts
const course = { title: "React Basics", durationWeeks: 4 };

// In JavaScript this silently gives undefined. TypeScript reports the typo.
// @ts-expect-error
console.log(course.durationWeek); // ❌ Did you mean 'durationWeeks'?
```

### TypeScript vs JavaScript

| Feature | JavaScript | TypeScript |
|---|---|---|
| Typing | Dynamic: checked while running | Static: checked before running |
| Type errors found | At runtime, possibly by a user | At compile time, by you |
| File extension | `.js` | `.ts` (`.tsx` with JSX) |
| Runs directly in browsers | Yes | No, types must be removed first |
| Interfaces, generics | No | Yes |
| Learning curve | Lower | Slightly higher |

### Static Typing and Type Inference

**Static typing** means every variable has a type that is known before the code runs. **Type inference** means TypeScript works that type out from the value, so you often do not need to write it.

```ts
// Inferred: no annotation needed
let username = "sara_dev";   // string
let loginCount = 3;          // number
const role = "admin";        // type is the literal "admin", because const cannot change

// Explicit: useful when there is no value yet
let lastLogin: Date;
lastLogin = new Date();

// The inferred type is enforced from then on
// @ts-expect-error
loginCount = "four"; // ❌ Type 'string' is not assignable to type 'number'
```

| Write the annotation | Let TypeScript infer |
|---|---|
| Function parameters | Variables with an initial value |
| Variables declared without a value | Most `const` declarations |
| Empty arrays (`const tags: string[] = []`) | Callback parameters in `map`, `filter`, etc. |
| Return types of shared or exported functions | Short local helper functions |

### Common mistakes

| Mistake | Why it happens | Fix |
|---|---|---|
| Expecting types to check API data | Types are erased, so nothing is checked at runtime | Validate the data yourself (see `unknown`) |
| Annotating everything | Habit from Java or C# | Rely on inference when the value makes the type obvious |
| Ignoring errors because JS is still produced | `tsc` emits output even with errors by default | Set `"noEmitOnError": true` |

---

## 2. Basic Types

### String, Number, Boolean

The three primitive types you use most. Always write them in **lowercase**.

```ts
const productName: string = "Mechanical Keyboard";
const price: number = 1450.5;      // integers and decimals are both "number"
const inStock: boolean = true;

// Template literals produce strings
const label: string = `${productName}: ${price.toFixed(2)} EGP`;

// Form inputs give strings, so convert before doing maths
const quantityFromInput = "3";
const total = price * Number(quantityFromInput);
```

**Common mistake:** using the uppercase wrapper types.

```ts
const wrong: String = "hello"; // allowed, but String is the wrapper object type
const plain: string = "hello"; // ✅ the primitive

// @ts-expect-error
const copy: string = wrong;    // ❌ 'String' is not assignable to 'string'
```

### Arrays

An array type describes the type of **every element**. `string[]` and `Array<string>` mean the same thing.

```ts
const enrolledStudents: string[] = ["Omar", "Nour", "Youssef"];
const quizScores: Array<number> = [88, 92, 75];

enrolledStudents.push("Hana");

// "score" is inferred as number, "average" as number
const average = quizScores.reduce((sum, score) => sum + score, 0) / quizScores.length;

// readonly blocks methods that change the array
const weekDays: readonly string[] = ["Sun", "Mon", "Tue"];
// @ts-expect-error
weekDays.push("Wed"); // ❌ push does not exist on a readonly array
```

**Common mistakes**

```ts
const cart: string[] = [];
// @ts-expect-error
cart.push(42); // ❌ only strings are allowed

// Reading past the end is NOT reported by default
const colors: string[] = ["red"];
const second = colors[1]; // typed as string, but it is undefined at runtime
console.log(second?.toUpperCase()); // guard it yourself
```

> Enable `"noUncheckedIndexedAccess": true` to make `colors[1]` have the type `string | undefined`.

### Objects

An object type lists each property and its type.

```ts
const instructor: { name: string; yearsTeaching: number; isRemote: boolean } = {
  name: "Mariam",
  yearsTeaching: 5,
  isRemote: false,
};

instructor.yearsTeaching += 1; // ✅

// @ts-expect-error
instructor.salary = 1000; // ❌ 'salary' is not part of the type
```

### Arrays of Objects

Describe one item, then add `[]`. This is the shape of most data you receive from an API.

```ts
const playlist: { title: string; seconds: number; liked: boolean }[] = [
  { title: "Intro to Flexbox", seconds: 540, liked: true },
  { title: "Grid in Practice", seconds: 780, liked: false },
];

// Autocomplete works inside every callback
const likedTitles = playlist.filter((video) => video.liked).map((video) => video.title);
const totalMinutes = playlist.reduce((sum, video) => sum + video.seconds, 0) / 60;
```

### Nested Objects

Object types can contain other object types.

```ts
const order: {
  id: number;
  customer: {
    name: string;
    address: { city: string; street: string };
  };
  items: { sku: string; qty: number }[];
} = {
  id: 5012,
  customer: { name: "Karim", address: { city: "Alexandria", street: "Fouad St." } },
  items: [{ sku: "USB-C-01", qty: 2 }],
};

console.log(order.customer.address.city); // Alexandria
```

> When a type gets this deep, give each level a name with an `interface` (section 8) or a type alias (section 9).

### Multidimensional Arrays

An array of arrays. Each extra `[]` adds one dimension.

```ts
// 2D: a cinema hall, where true means the seat is taken
const seats: boolean[][] = [
  [false, true, false],
  [true, true, false],
];

const freeSeats = seats.flat().filter((taken) => !taken).length; // 3

// 2D: rows of a spreadsheet
const sheet: string[][] = [
  ["Name", "Track"],
  ["Laila", "Frontend"],
];

// 3D: [week][day][session]
const timetable: string[][][] = [[["HTML", "CSS"], ["Git"]]];
console.log(timetable[0]?.[0]?.[1]); // CSS
```

### Object Type vs `{}`

These look similar but accept very different values.

| Type | Accepts | Rejects | Use it for |
|---|---|---|---|
| `{ name: string }` | Objects with that shape | Missing or wrong properties | **Almost always** |
| `object` | Objects, arrays, functions | Primitives, `null`, `undefined` | "Any non-primitive" |
| `{}` | Everything except `null` and `undefined` | `null`, `undefined` | Rarely: "any value that exists" |
| `Object` | Same range as `{}` in practice | `null`, `undefined` | Avoid |

```ts
const a: {} = "text";        // ✅ surprising: {} does NOT mean "empty object"
const b: {} = 42;            // ✅
const c: object = [1, 2, 3]; // ✅ arrays are objects

// @ts-expect-error
const d: object = "text";    // ❌ a string is a primitive

// @ts-expect-error
const e: {} = null;          // ❌

const settings: object = { theme: "dark" };
// @ts-expect-error
console.log(settings.theme); // ❌ "object" says nothing about properties
```

For an object with unknown keys, use `Record<string, unknown>` (see section 12).

---

## 3. Special Types

| Type | Meaning | Can you use the value freely? | Typical use |
|---|---|---|---|
| `any` | Turn type checking off | Yes (unsafe) | Temporary migration from JS |
| `unknown` | Some value, not yet checked | No, narrow it first | API data, `JSON.parse`, `catch` |
| `void` | No useful return value | Nothing to use | Event handlers, loggers |
| `null` / `undefined` | Intentionally empty / not set | Only after a check | Missing data |
| `never` | A value that can never exist | Nothing to use | Throwing, exhaustive checks |

### Any

`any` disables checking for a value and for everything you get from it.

```ts
let legacyConfig: any = { port: 3000 };

legacyConfig.start();                      // no error, but crashes at runtime
const port: string = legacyConfig.port;    // no error, but it is really a number
```

**Common mistake:** using `any` to silence an error. The error moves from your editor to your users. `JSON.parse` returns `any`, so annotate its result as `unknown`.

### Unknown

`unknown` is the safe version of `any`. You must prove what the value is before using it. This proof is called **narrowing**.

```ts
function readPrice(rawJson: string): number {
  const data: unknown = JSON.parse(rawJson);

  // @ts-expect-error
  data.price; // ❌ 'data' is of type 'unknown'

  // Narrow step by step: object, not null, has "price", price is a number
  if (typeof data === "object" && data !== null && "price" in data && typeof data.price === "number") {
    return data.price; // ✅ TypeScript knows this is a number
  }
  throw new Error("Invalid product data");
}

// In strict mode the caught value is unknown, because anything can be thrown
try {
  readPrice("not json");
} catch (error) {
  const message = error instanceof Error ? error.message : String(error);
  console.log(message);
}
```

### Void

`void` is the return type of a function that does something but returns nothing useful.

```ts
function logActivity(action: string): void {
  console.log(`[${new Date().toISOString()}] ${action}`);
}

const result = logActivity("User signed in");
// @ts-expect-error
result.toString(); // ❌ there is nothing to use
```

### Null and Undefined

`undefined` usually means "not provided yet". `null` usually means "deliberately empty". In strict mode you must include them in the type and check before use.

```ts
let selectedCoupon: string | null = null;   // nothing chosen
let uploadedAt: Date | undefined;           // not happened yet

function applyCoupon(code: string | null): string {
  // @ts-expect-error
  code.toUpperCase(); // ❌ 'code' is possibly 'null'

  if (code === null) return "No discount";
  return `Applied ${code.toUpperCase()}`;   // ✅ narrowed to string
}

// ?? falls back only for null and undefined
const itemsPerPage: number | undefined = 0;
console.log(itemsPerPage ?? 10); // 0  ✅ keeps the real zero
console.log(itemsPerPage || 10); // 10 ❌ treats 0 as missing
```

### Never

`never` means "this cannot happen". A function returns `never` if it always throws or loops forever.

```ts
function fail(message: string): never {
  throw new Error(message);
}

// Exhaustive check: the compiler warns you when a new case is not handled
type PaymentMethod = "cash" | "card" | "wallet";

function feeFor(method: PaymentMethod): number {
  switch (method) {
    case "cash":
      return 0;
    case "card":
      return 5;
    case "wallet":
      return 2;
    default: {
      // Every case is handled, so "method" is never here.
      // Add "bank" to PaymentMethod and this line becomes an error.
      const unreachable: never = method;
      return fail(`Unhandled method: ${unreachable}`);
    }
  }
}
```

**Common mistake:** confusing `void` and `never`. A `void` function finishes normally. A `never` function does not finish at all.

---

## 4. Union Types

### Using the `|` operator

A union says a value can be **one of several types**.

```ts
let studentId: string | number;
studentId = 1042;        // ✅
studentId = "ST-1042";   // ✅
// @ts-expect-error
studentId = true;        // ❌

// Literal unions restrict a value to an exact set
type Size = "S" | "M" | "L";
const shirt: Size = "M";
// @ts-expect-error
const bad: Size = "XL";  // ❌ catches invalid values and typos

// Arrays: note the parentheses
const mixed: (string | number)[] = [1, "two"];   // an array holding both
const either: string | number[] = "one string";  // a string OR a number array
```

### Practical examples of union types

You can only use what **all** members share until you narrow.

```ts
function formatId(id: string | number): string {
  // @ts-expect-error
  id.toUpperCase(); // ❌ numbers have no toUpperCase

  if (typeof id === "number") {
    return `ST-${id.toString().padStart(5, "0")}`;
  }
  return id.toUpperCase(); // only string is left
}
```

**Discriminated unions** give each member a shared tag property. They are ideal for request states in a UI.

```ts
type RequestState =
  | { status: "loading" }
  | { status: "success"; courses: string[] }
  | { status: "error"; message: string };

function render(state: RequestState): string {
  switch (state.status) {
    case "loading":
      return "Loading...";
    case "success":
      return state.courses.join(", "); // "courses" exists only in this branch
    case "error":
      return `Failed: ${state.message}`;
  }
}
```

Other narrowing tools:

```ts
type EmailContact = { email: string };
type PhoneContact = { phone: string };

function describe(value: EmailContact | PhoneContact | Date | string[]): string {
  if (Array.isArray(value)) return value.join(", ");          // arrays
  if (value instanceof Date) return value.toDateString();     // class instances
  if ("email" in value) return value.email;                   // property check
  return value.phone;
}
```

**Common mistake:** `status: string` instead of `status: "paid" | "pending"`. A plain `string` accepts `"payed"` without complaint.

---

## 5. Tuple Types

### What are tuples?

A tuple is an array with a **fixed length** where **each position has its own type**.

### Fixed positions and types

```ts
// [name, score]
let topStudent: [string, number] = ["Salma", 97];

// @ts-expect-error
topStudent = [97, "Salma"];       // ❌ wrong order
// @ts-expect-error
topStudent = ["Salma", 97, true]; // ❌ too many elements

// Named elements document what each position means
type Coordinates = [latitude: number, longitude: number];
const office: Coordinates = [30.0444, 31.2357];

// Optional and rest elements
type LogEntry = [level: string, message: string, code?: number];
type Roster = [leader: string, ...members: string[]];

const entry: LogEntry = ["warn", "Disk almost full"];
const team: Roster = ["Adel", "Mona", "Tarek"];
```

### Practical examples

```ts
// 1. Returning two related values (the same idea as React's useState)
function createCounter(start: number): [() => number, () => void] {
  let count = start;
  const read = () => count;
  const increment = () => { count++; };
  return [read, increment];
}
const [getLikes, addLike] = createCounter(10);
addLike();
console.log(getLikes()); // 11

// 2. Key and value pairs
const headers: [string, string][] = [
  ["Content-Type", "application/json"],
  ["Accept-Language", "ar-EG"],
];
const headerMap = new Map(headers);

// 3. A read-only tuple for constant data
const rgbBrand: readonly [number, number, number] = [13, 110, 253];
// @ts-expect-error
rgbBrand[0] = 0; // ❌
```

| | Array | Tuple |
|---|---|---|
| Length | Any | Fixed (unless optional or rest) |
| Types | One element type (or a union) | One type per position |
| Example | `number[]` | `[string, number]` |
| Use for | Lists of similar items | Small grouped values |

### Common mistakes

```ts
// Without an annotation, TypeScript infers an array, not a tuple
const inferred = ["Salma", 97];            // (string | number)[]
const fixed = ["Salma", 97] as const;      // readonly ["Salma", 97]

// push() is still allowed on a mutable tuple
const pair: [string, number] = ["a", 1];
pair.push(2); // no error. Use "readonly [string, number]" to block this
```

If a tuple has more than two or three positions, an object with named properties is usually clearer.

---

## 6. Functions

### Function Parameter Types

Annotate every parameter. TypeScript then checks both the type and the number of arguments.

```ts
function bookRoom(guest: string, nights: number): string {
  return `${guest} booked ${nights} night(s)`;
}

bookRoom("Heba", 3);
// @ts-expect-error
bookRoom("Heba");        // ❌ expected 2 arguments
// @ts-expect-error
bookRoom("Heba", "3");   // ❌ string is not a number

// Object parameter with destructuring: the type goes after the whole pattern
function createProfile({ name, age }: { name: string; age: number }): string {
  return `${name} (${age})`;
}

// Rest parameters are typed as arrays
function sumExpenses(...amounts: number[]): number {
  return amounts.reduce((total, amount) => total + amount, 0);
}
```

### Optional Parameters

Add `?` when a caller may leave the argument out. Inside the function its type includes `undefined`.

```ts
function formatName(first: string, last: string, title?: string): string {
  // title is string | undefined
  return title ? `${title} ${first} ${last}` : `${first} ${last}`;
}

formatName("Amr", "Hassan");
formatName("Amr", "Hassan", "Dr.");
```

**Common mistake:** placing a required parameter after an optional one. Arguments are matched by position, so this is not allowed.

```ts
// @ts-expect-error
function broken(title?: string, name: string) {} // ❌
```

### Default Parameters

A default value is used when the argument is missing or `undefined`. The type is inferred from the default.

```ts
function paginate(page = 1, perPage = 20): string {
  return `?page=${page}&limit=${perPage}`;
}

paginate();               // "?page=1&limit=20"
paginate(3);              // "?page=3&limit=20"
paginate(undefined, 50);  // "?page=1&limit=50"
```

| | Optional `x?: number` | Default `x = 5` |
|---|---|---|
| Can be omitted | Yes | Yes |
| Value when omitted | `undefined` | `5` |
| Type inside the function | `number \| undefined` | `number` |

### Function Return Types

Write the return type after the parameter list. It stops you from returning the wrong thing by accident.

```ts
function isAdult(age: number): boolean {
  return age >= 18;
}

function findCoupon(code: string): number | undefined {
  const coupons = new Map([["WELCOME", 10]]);
  return coupons.get(code); // may not exist, and the type says so
}

// async functions return a Promise
async function fetchTitle(id: number): Promise<string> {
  const response = await fetch(`https://jsonplaceholder.typicode.com/posts/${id}`);
  const data: unknown = await response.json();
  if (typeof data === "object" && data !== null && "title" in data) {
    return String(data.title);
  }
  throw new Error("No title found");
}
```

### Void Return Type

```ts
function highlight(element: HTMLElement): void {
  element.classList.add("table-warning");
}

// A callback typed to return void MAY return a value. The value is ignored.
const names: string[] = [];
["a", "b"].forEach((letter) => names.push(letter)); // push returns a number: fine
```

### Function Types

A function type describes a function's parameters and return value, so you can reuse it.

```ts
type PriceRule = (price: number) => number;

// Parameter types are inferred from PriceRule
const studentDiscount: PriceRule = (price) => price * 0.8;
const addVat: PriceRule = (price) => price * 1.14;

const rules: PriceRule[] = [studentDiscount, addVat];
const finalPrice = rules.reduce((price, rule) => rule(price), 100); // 91.2
```

**Common mistake:** using the type `Function`. It accepts any function and gives no information about arguments or results. Write the signature, such as `() => void`.

### Callback Functions

A callback is a function passed to another function. Type it like any other parameter.

```ts
function uploadFile(
  fileName: string,
  onProgress: (percent: number) => void,
  onDone?: (url: string) => void, // optional callback
): void {
  onProgress(50);
  onProgress(100);
  onDone?.(`/files/${fileName}`);  // call only if provided
}

uploadFile(
  "cv.pdf",
  (percent) => console.log(`${percent}%`), // percent is inferred as number
  (url) => console.log(`Saved at ${url}`),
);
```

**Common mistake:** marking callback parameters optional (`(percent?: number) => void`) to mean "the caller may ignore it". Callbacks can always ignore parameters. The `?` instead means *you* might call it without the value.

---

## 7. Classes in TypeScript

### Defining properties with types

Declare properties with their types, then assign them in the constructor or give them a default.

```ts
class BankAccount {
  owner: string;                      // public by default
  private balance: number = 0;        // only usable inside this class
  readonly accountNumber: string;     // set once
  protected history: string[] = [];   // this class and subclasses

  constructor(owner: string, accountNumber: string) {
    this.owner = owner;
    this.accountNumber = accountNumber;
  }

  deposit(amount: number): void {
    if (amount <= 0) throw new Error("Amount must be positive");
    this.balance += amount;
    this.history.push(`+${amount}`);
  }

  getBalance(): number {
    return this.balance;
  }
}

const account = new BankAccount("Rana", "AC-001");
account.deposit(500);

// @ts-expect-error
account.balance = 1_000_000;       // ❌ private
// @ts-expect-error
account.accountNumber = "AC-999";  // ❌ readonly
```

| Modifier | Inside class | Subclasses | Outside |
|---|---|---|---|
| `public` | ✅ | ✅ | ✅ |
| `protected` | ✅ | ✅ | ❌ |
| `private` | ✅ | ❌ | ❌ |

> `private` is checked by the compiler only. JavaScript's `#balance` syntax is also private at runtime.

**Parameter properties** are a shortcut that declares and assigns in one place:

```ts
class Lesson {
  constructor(public title: string, private minutes: number) {}

  summary(): string {
    return `${this.title} (${this.minutes} min)`;
  }
}
```

> Tools that only strip types (such as projects with `erasableSyntaxOnly` enabled) reject this shortcut. Use the long form there.

**Common mistake:** declaring a property and never assigning it.

```ts
class Ticket {
  // @ts-expect-error
  code: string; // ❌ no initializer and not assigned in the constructor
}
```

### Using a class as a type

A class name is also a type that describes its instances.

```ts
class Product {
  constructor(public name: string, public price: number) {}

  priceWithTax(): number {
    return this.price * 1.14;
  }
}

function printReceipt(product: Product): string {
  return `${product.name}: ${product.priceWithTax().toFixed(2)}`;
}

printReceipt(new Product("Mouse", 300));

// @ts-expect-error
printReceipt({ name: "Mouse", price: 300 }); // ❌ priceWithTax is missing
```

TypeScript compares **shapes**, not class names. An object with all the same public members is accepted. A class with `private` members is only matched by its own instances.

### Creating variables and arrays using a class type

```ts
class Student {
  constructor(public name: string, public grades: number[] = []) {}

  average(): number {
    if (this.grades.length === 0) return 0;
    return this.grades.reduce((a, b) => a + b, 0) / this.grades.length;
  }
}

const monitor: Student = new Student("Ziad", [90, 85]);

const classroom: Student[] = [
  monitor,
  new Student("Farida", [95, 98]),
  new Student("Seif"),
];

const honorRoll: Student[] = classroom.filter((s) => s.average() >= 90);

// Find may fail, so the type is Student | undefined
const found: Student | undefined = classroom.find((s) => s.name === "Seif");
```

**Common mistake:** assuming `JSON.parse` gives you class instances. It gives plain objects with no methods. Rebuild them:

```ts
class Student {
  constructor(public name: string) {}
  greet(): string { return `Hi, ${this.name}`; }
}

const saved = '[{"name":"Ziad"}]';
const raw = JSON.parse(saved) as { name: string }[]; // plain data
const students = raw.map((item) => new Student(item.name)); // real instances
students[0]?.greet(); // ✅ works
```

---

## 8. Interfaces

### Defining interfaces

An interface is a named description of an object's shape. It produces no JavaScript.

```ts
interface Course {
  id: number;
  title: string;
  tags: string[];
  instructor: Instructor;               // interfaces can reference each other
  enroll(studentName: string): boolean; // method signature
}

interface Instructor {
  name: string;
  email: string;
}

const reactCourse: Course = {
  id: 7,
  title: "React Fundamentals",
  tags: ["frontend", "react"],
  instructor: { name: "Dina", email: "dina@example.com" },
  enroll: (studentName) => studentName.length > 0,
};
```

A class can promise to follow an interface with `implements`:

```ts
interface Notifier {
  send(message: string): void;
}

class EmailNotifier implements Notifier {
  send(message: string): void {
    console.log(`Email: ${message}`);
  }
}

class SmsNotifier implements Notifier {
  send(message: string): void {
    console.log(`SMS: ${message.slice(0, 160)}`);
  }
}

const channels: Notifier[] = [new EmailNotifier(), new SmsNotifier()];
channels.forEach((channel) => channel.send("Class starts at 6 PM"));
```

### Optional Properties (`?`)

```ts
interface UserProfile {
  username: string;
  bio?: string;
  social?: { github?: string };
}

const user: UserProfile = { username: "nada" };

// @ts-expect-error
user.bio.length;                      // ❌ bio is possibly undefined
const bioLength = user.bio?.length ?? 0;
const github = user.social?.github ?? "Not linked";
```

### Readonly Properties

`readonly` allows a value to be set at creation and never reassigned.

```ts
interface Invoice {
  readonly id: string;
  readonly lines: string[];
  paid: boolean;
}

const invoice: Invoice = { id: "INV-1", lines: ["Hosting"], paid: false };
invoice.paid = true;          // ✅
// @ts-expect-error
invoice.id = "INV-2";         // ❌
invoice.lines.push("Domain"); // ⚠️ allowed: readonly is shallow
```

**Common mistake:** expecting `readonly` to freeze nested data. Use `readonly string[]` to protect the array contents too.

### Extending Interfaces

`extends` copies the members of one or more interfaces and adds new ones.

```ts
interface Person {
  name: string;
  email: string;
}

interface Timestamped {
  createdAt: Date;
}

// Multiple parents are allowed
interface Trainee extends Person, Timestamped {
  track: "frontend" | "backend";
}

const trainee: Trainee = {
  name: "Mostafa",
  email: "mostafa@example.com",
  createdAt: new Date(),
  track: "frontend",
};

const people: Person[] = [trainee]; // a Trainee can be used as a Person
```

### Declaration Merging

Two interfaces with the **same name** in the same scope are combined.

```ts
interface AppSettings {
  theme: "light" | "dark";
}

interface AppSettings {
  language: "ar" | "en";
}

// Both properties are now required
const settings: AppSettings = { theme: "dark", language: "ar" };
```

The real use is extending types you did not write, such as adding a property to `window`:

```ts
export {}; // makes this file a module, which "declare global" requires

declare global {
  interface Window {
    appVersion?: string;
  }
}

window.appVersion = "2.1.0"; // ✅ no error
```

**Common mistake:** merging by accident. Naming your own interface `Event`, `Comment` or `Request` in a non-module file merges it with the built-in browser type, which causes confusing "missing property" errors.

---

## 9. Type Aliases

### Defining Type Aliases

`type` gives a name to **any** type: a primitive, union, tuple, function or object.

```ts
type UserId = string;
type Percentage = number;
type Validator = (value: string) => boolean;

const isEgyptianMobile: Validator = (value) => /^01[0125]\d{8}$/.test(value);
```

**Common mistake:** thinking an alias creates a new, separate type. It is only another name.

```ts
type UserId = string;
type OrderId = string;

const orderId: OrderId = "ORD-9";
const userId: UserId = orderId; // no error: both are just string
```

### Using Type Aliases with Objects

```ts
type Recipe = {
  name: string;
  minutes: number;
  ingredients: Ingredient[];
};

type Ingredient = {
  item: string;
  grams?: number;
};

const koshari: Recipe = {
  name: "Koshari",
  minutes: 60,
  ingredients: [{ item: "Rice", grams: 200 }, { item: "Lentils" }],
};
```

### Using Type Aliases with Unions and Tuples

```ts
type Theme = "light" | "dark" | "system";
type ID = number | string;
type PriceRange = [min: number, max: number];

type ApiResult =
  | { ok: true; data: string[] }
  | { ok: false; error: string };

const budget: PriceRange = [500, 2000];

function show(result: ApiResult): string {
  // "ok" tells TypeScript which member we have
  return result.ok ? result.data.join(", ") : result.error;
}
```

### Intersection Types (`&`)

An intersection requires **all** members of every combined type.

```ts
type Identifiable = { id: number };
type Auditable = { createdBy: string; updatedAt: Date };
type Article = { title: string; body: string };

type StoredArticle = Article & Identifiable & Auditable;

const post: StoredArticle = {
  id: 1,
  title: "CSS Grid",
  body: "...",
  createdBy: "yara",
  updatedAt: new Date(),
};
```

| Operator | Name | Value must be | Example |
|---|---|---|---|
| `A \| B` | Union | A **or** B | `string \| number` |
| `A & B` | Intersection | A **and** B | `Article & Auditable` |

**Common mistake:** intersecting types that conflict. The property becomes `never`, so no value fits.

```ts
type A = { code: string };
type B = { code: number };
type Impossible = A & B; // code is string & number, which is never

// @ts-expect-error
const x: Impossible = { code: "1" }; // ❌
```

### Interface vs Type Alias

| Feature | `interface` | `type` |
|---|---|---|
| Object shapes | ✅ | ✅ |
| Unions, tuples, primitives | ❌ | ✅ |
| Combine types | `extends` | `&` |
| Declaration merging | ✅ | ❌ (duplicate name error) |
| Class `implements` | ✅ | ✅ (object types, not unions) |
| Conflicting properties | Reported at the declaration | Silently become `never` |

**Rule of thumb:** use `interface` for object shapes and class contracts. Use `type` for unions, tuples, function types and combinations. Above all, be consistent within a project.

---

## 10. Generics

### What are Generics?

A generic is a **type variable**. It lets one piece of code work with many types while remembering which one it received.

```ts
// With any: the type information is lost
function firstAny(items: any[]): any {
  return items[0];
}

// With a generic: T is filled in by each call
function first<T>(items: T[]): T | undefined {
  return items[0];
}

const a = firstAny([1, 2, 3]); // any
const b = first([1, 2, 3]);    // number | undefined
const c = first(["x", "y"]);   // string | undefined
```

| | `any` | `unknown` | Generic `<T>` |
|---|---|---|---|
| Accepts any type | ✅ | ✅ | ✅ |
| Remembers the type | ❌ | ❌ | ✅ |
| Safe to use | ❌ | After narrowing | ✅ |

### Generic Functions

Declare the type variable in `<>` before the parameters.

```ts
function shuffle<T>(items: readonly T[]): T[] {
  return [...items].sort(() => Math.random() - 0.5); // fine for demos, not unbiased
}

// Arrow function form (in .tsx files write <T,> instead of <T>)
const lastItem = <T>(items: T[]): T | undefined => items[items.length - 1];

const questions = shuffle(["What is a closure?", "What is the DOM?"]); // string[]
```

### Generic Parameters

You can use several type variables and **constrain** them with `extends`.

```ts
// Two independent types
function pair<K, V>(key: K, value: V): [K, V] {
  return [key, value];
}

// Constraint: T must have a numeric price
function cheapest<T extends { price: number }>(items: T[]): T | undefined {
  return [...items].sort((a, b) => a.price - b.price)[0];
}

const deal = cheapest([
  { name: "SSD", price: 1800 },
  { name: "RAM", price: 1200 },
]);
console.log(deal?.name); // the "name" property is kept

// keyof: the key must really exist on the object
function pluck<T, K extends keyof T>(items: T[], key: K): T[K][] {
  return items.map((item) => item[key]);
}

const users = [{ name: "Ola", age: 22 }];
const ages = pluck(users, "age"); // number[]
// @ts-expect-error
pluck(users, "salary");           // ❌ not a key of the object
```

Interfaces, type aliases and classes can be generic too, with optional defaults:

```ts
interface ApiResponse<TData = unknown> {
  status: number;
  data: TData;
}

class Queue<T> {
  private items: T[] = [];

  add(item: T): void {
    this.items.push(item);
  }

  next(): T | undefined {
    return this.items.shift();
  }
}

const tickets = new Queue<{ id: number; issue: string }>();
tickets.add({ id: 1, issue: "Login fails" });

const response: ApiResponse<string[]> = { status: 200, data: ["HTML", "CSS"] };
```

### Generic Return Types

The return type can be built from the type variable.

```ts
type Result<T> = { ok: true; value: T } | { ok: false; error: string };

function parseNumber(text: string): Result<number> {
  const value = Number(text);
  return Number.isNaN(value) ? { ok: false, error: "Not a number" } : { ok: true, value };
}

function groupBy<T>(items: T[], getKey: (item: T) => string): Record<string, T[]> {
  const groups: Record<string, T[]> = {};
  for (const item of items) {
    (groups[getKey(item)] ??= []).push(item); // create the group if missing
  }
  return groups;
}

const byCity = groupBy(
  [{ name: "Ali", city: "Giza" }, { name: "Mai", city: "Tanta" }],
  (person) => person.city,
);
```

### Type Inference with Generics

Usually TypeScript works out `T` from the arguments. Specify it when there is nothing to infer from.

```ts
function wrap<T>(value: T): { value: T } {
  return { value };
}

const auto = wrap(25);                     // T inferred as number
const manual = wrap<string | number>(25);  // T chosen by you

// Nothing to infer from, so state the type
const selectedIds = new Set<number>();
const cache = new Map<string, Date>();
```

### Practical examples

A typed `localStorage` helper:

```ts
function save<T>(key: string, value: T): void {
  localStorage.setItem(key, JSON.stringify(value));
}

// The guard checks the data at runtime, so T is proven and not just claimed
function load<T>(key: string, isValid: (data: unknown) => data is T, fallback: T): T {
  const raw = localStorage.getItem(key);
  if (raw === null) return fallback;
  try {
    const data: unknown = JSON.parse(raw);
    return isValid(data) ? data : fallback;
  } catch {
    return fallback;
  }
}

// "data is string[]" is a type predicate: true means data is a string[]
const isStringArray = (data: unknown): data is string[] =>
  Array.isArray(data) && data.every((item) => typeof item === "string");

save("recentSearches", ["flexbox", "promises"]);
const searches = load("recentSearches", isStringArray, []); // string[]
```

### Common mistakes

```ts
// 1. Assuming T has a property without a constraint
function length<T>(value: T): number {
  // @ts-expect-error
  return value.length; // ❌ add <T extends { length: number }>
}

// 2. A generic used once adds nothing
function log<T>(value: T): void {} // simpler: (value: unknown): void

// 3. <T> as a disguised type assertion: nothing verifies it
function parse<T>(json: string): T {
  return JSON.parse(json);
}
const age = parse<number>('"twenty"'); // typed number, actually a string
```

---

## 11. Enums

An enum is a named set of constants. Unlike most TypeScript features, it **produces real JavaScript**.

### Numeric Enums

Members are numbered from `0` unless you choose values.

```ts
enum Priority {
  Low = 1,   // start at 1
  Medium,    // 2
  High,      // 3
}

const bugPriority: Priority = Priority.High;
console.log(bugPriority >= Priority.Medium); // true: numbers can be compared
console.log(Priority[3]);                    // "High": reverse mapping

// @ts-expect-error
const bad: Priority = 99; // ❌ not a member value
```

### String Enums

Each member needs an explicit string. The values stay readable in logs and APIs.

```ts
enum OrderStatus {
  Pending = "PENDING",
  Shipped = "SHIPPED",
  Delivered = "DELIVERED",
}

const status: OrderStatus = OrderStatus.Pending;

// @ts-expect-error
const typed: OrderStatus = "PENDING"; // ❌ use OrderStatus.Pending
```

### Practical examples

```ts
enum Role {
  Student = "student",
  Mentor = "mentor",
  Admin = "admin",
}

// Record forces you to cover every member
const permissions: Record<Role, string[]> = {
  [Role.Student]: ["view"],
  [Role.Mentor]: ["view", "grade"],
  [Role.Admin]: ["view", "grade", "delete"],
};

function can(role: Role, action: string): boolean {
  return permissions[role].includes(action);
}

// Converting outside text into an enum safely
function toRole(text: string): Role | undefined {
  return Object.values(Role).find((role) => role === text);
}

console.log(can(Role.Mentor, "grade"), toRole("admin"));
```

| | Numeric enum | String enum | Literal union |
|---|---|---|---|
| Example value | `0`, `1`, `2` | `"PENDING"` | `"pending"` |
| JavaScript output | Object | Object | None |
| Reverse mapping | ✅ | ❌ | ❌ |
| Readable when logged | ❌ | ✅ | ✅ |
| List values at runtime | Needs filtering | `Object.values` | Needs a separate array |

### Common mistakes

- **Looping over a numeric enum** with `Object.values` returns names *and* numbers because of reverse mapping.
- **Reordering numeric members** changes their values and can corrupt saved data. Assign values explicitly if you store them.
- **Using enums where type stripping is required.** Projects with `erasableSyntaxOnly` (including recent Vite TypeScript templates) and Node's built-in type stripping reject them. Use this pattern instead:

```ts
const Status = {
  Draft: "draft",
  Published: "published",
} as const;

// Builds the union "draft" | "published" from the object
type Status = (typeof Status)[keyof typeof Status];

const current: Status = Status.Draft;
```

---

## 12. Utility Types

Utility types build a **new type from an existing one**, so you do not repeat yourself. The original type is not changed.

| Utility | Does | Syntax | Use when |
|---|---|---|---|
| `Partial<T>` | Makes all properties optional | `Partial<User>` | Updates, drafts |
| `Pick<T, K>` | Keeps only keys `K` | `Pick<User, "id" \| "name">` | You need a few fields |
| `Omit<T, K>` | Removes keys `K` | `Omit<User, "password">` | You need all but a few |
| `Readonly<T>` | Makes all properties read-only | `Readonly<User>` | Data that must not be mutated |
| `Record<K, V>` | Object with keys `K` and values `V` | `Record<string, number>` | Lookup tables |

### Partial

Perfect for update functions where the caller sends only what changed.

```ts
interface Employee {
  id: number;
  name: string;
  department: string;
  salary: number;
}

// Result: { id?: number; name?: string; department?: string; salary?: number }
type EmployeeDraft = Partial<Employee>;

function updateEmployee(current: Employee, changes: Partial<Omit<Employee, "id">>): Employee {
  return { ...current, ...changes }; // id cannot be changed
}

const draft: EmployeeDraft = { name: "New hire" };
const before: Employee = { id: 1, name: "Sami", department: "QA", salary: 9000 };
const after = updateEmployee(before, { department: "DevOps" });
```

### Pick

Choose the fields a component or response needs.

```ts
interface Movie {
  id: number;
  title: string;
  synopsis: string;
  year: number;
  fileSizeMb: number;
}

// Result: { id: number; title: string; year: number }
type MovieCard = Pick<Movie, "id" | "title" | "year">;

function toCard({ id, title, year }: Movie): MovieCard {
  return { id, title, year };
}
```

### Omit

Remove fields that should not be exposed or do not exist yet.

```ts
interface Account {
  id: string;
  email: string;
  passwordHash: string;
  createdAt: Date;
}

type PublicAccount = Omit<Account, "passwordHash">;     // safe to send to the browser
type NewAccount = Omit<Account, "id" | "createdAt">;    // the server adds these

function createAccount(input: NewAccount): Account {
  return { ...input, id: crypto.randomUUID(), createdAt: new Date() };
}
```

**Common mistake:** thinking `Omit` removes data. It only changes the type.

```ts
interface Account { email: string; passwordHash: string }

const full: Account = { email: "a@b.com", passwordHash: "x9f..." };
const view: Omit<Account, "passwordHash"> = full; // allowed
console.log(JSON.stringify(view));                // ⚠️ the hash is still there

const { passwordHash, ...safe } = full;           // ✅ really removes it
```

### Readonly

```ts
interface GameConfig {
  maxPlayers: number;
  maps: string[];
}

const config: Readonly<GameConfig> = { maxPlayers: 4, maps: ["desert"] };

// @ts-expect-error
config.maxPlayers = 8;     // ❌ read-only
config.maps.push("snow");  // ⚠️ allowed: Readonly is shallow
```

### Record

```ts
type Weekday = "sun" | "mon" | "tue";

// Every key in the union is required
const openingHours: Record<Weekday, [open: number, close: number]> = {
  sun: [9, 17],
  mon: [9, 17],
  tue: [10, 14],
};

// With string keys, any key is allowed, and a lookup can miss
const stock: Record<string, number> = { "USB-HUB": 14 };
const count = stock["HDMI"] ?? 0; // add the fallback yourself
```

### Combining utility types

```ts
interface Task {
  id: number;
  title: string;
  done: boolean;
  createdAt: Date;
}

type TaskForm = Omit<Task, "id" | "createdAt">;            // create form
type TaskPatch = Partial<TaskForm>;                        // edit request
type TaskSummary = Readonly<Pick<Task, "id" | "title">>;   // display only
type TasksById = Record<Task["id"], Task>;                 // fast lookup
```

---

## 13. Type Assertions and DOM Manipulation

### Working with DOM Elements in TypeScript

TypeScript cannot see your HTML. Lookups can return `null`, and often return a general element type.

```ts
const heading = document.getElementById("page-title");   // HTMLElement | null
const button = document.querySelector("button");         // HTMLButtonElement | null (from tag name)
const field = document.querySelector("#email");          // Element | null (id says nothing)
const cards = document.querySelectorAll<HTMLDivElement>(".card"); // generic form

if (heading) {
  heading.textContent = "Dashboard"; // safe inside the check
}

cards.forEach((card) => card.classList.add("shadow-sm"));
```

| Element | Type | Useful members |
|---|---|---|
| `<input>` | `HTMLInputElement` | `value`, `checked`, `valueAsNumber`, `files` |
| `<select>` | `HTMLSelectElement` | `value`, `selectedOptions` |
| `<textarea>` | `HTMLTextAreaElement` | `value` |
| `<form>` | `HTMLFormElement` | `reset()`, `elements` |
| `<button>` | `HTMLButtonElement` | `disabled`, `type` |
| `<img>` | `HTMLImageElement` | `src`, `alt` |
| `<a>` | `HTMLAnchorElement` | `href` |

### Type Assertions using `as`

An assertion tells the compiler "trust me, this value has this type".

```ts
const emailInput = document.getElementById("email") as HTMLInputElement;
console.log(emailInput.value);

// Be honest about null when the element may be missing
const search = document.getElementById("search") as HTMLInputElement | null;
```

> An assertion **converts nothing and checks nothing**. If the element is a `<div>` or is missing, you get a wrong value or a crash at runtime.

```ts
const typed = "42";
// @ts-expect-error
const wrong = typed as number; // ❌ the types do not overlap
const right = Number(typed);   // ✅ a real conversion
```

### Non-null Assertion Operator (`!`)

`!` removes `null` and `undefined` from a type. Like `as`, it has no runtime effect.

```ts
// Use only when the element is certainly in your static HTML
const app = document.getElementById("app")!; // HTMLElement
app.textContent = "Ready";                   // crashes if #app does not exist
```

### Optional Chaining (`?.`)

`?.` is real JavaScript. If the left side is `null` or `undefined`, it stops and returns `undefined`.

```ts
const banner = document.getElementById("promo-banner");

banner?.remove();                                   // does nothing if missing
const text = banner?.textContent?.trim() ?? "None"; // with a fallback

// @ts-expect-error
banner?.textContent = "Sale"; // ❌ cannot assign through ?.

if (banner) banner.textContent = "Sale"; // ✅
```

### Understanding the difference between these approaches

| Approach | Affects runtime? | If the element is missing | Use when |
|---|---|---|---|
| `as Type` | No | Crashes on first use | You know the element type |
| `!` | No | Crashes on first use | You know it exists |
| `?.` | **Yes** | Skips safely | It is genuinely optional |
| `if (el)` | **Yes** | Your code decides | You need several statements |
| `instanceof` | **Yes** | Your code decides | You want existence **and** type proven |

### Type Casting with HTMLInputElement and other DOM elements

TypeScript's "casting" is only an assertion. The safest option is a real check with `instanceof`.

```ts
const quantity = document.querySelector("#quantity");

if (quantity instanceof HTMLInputElement) {
  const amount = quantity.valueAsNumber; // fully typed and verified
  console.log(Number.isNaN(amount) ? 0 : amount);
}

// A reusable helper: finds the element or fails with a clear message
function getElement<T extends Element>(selector: string, type: new () => T): T {
  const element = document.querySelector(selector);
  if (!(element instanceof type)) {
    throw new Error(`Expected ${type.name} at "${selector}"`);
  }
  return element;
}

const form = getElement("#signup", HTMLFormElement);
const country = getElement("#country", HTMLSelectElement);
const newsletter = getElement("#newsletter", HTMLInputElement);

form.addEventListener("submit", (event) => {
  event.preventDefault(); // "event" is inferred as SubmitEvent
  console.log(country.value, newsletter.checked);
});
```

Events: `event.target` is a general `EventTarget`, so narrow it.

```ts
document.addEventListener("input", (event) => {
  // @ts-expect-error
  event.target.value; // ❌ EventTarget has no "value"

  if (event.target instanceof HTMLInputElement) {
    console.log(event.target.value); // ✅
  }
});
```

### Common mistakes

| Mistake | Why it happens | Fix |
|---|---|---|
| `as HTMLInputElement` on a `<select>` | Assertions are not verified | Use `instanceof` |
| `!` everywhere | It silences errors quickly | Check, or use `?.` |
| `input.value + 1` gives `"51"` | `value` is always a string | `Number(input.value)` or `valueAsNumber` |
| Element is `null` although it is in the HTML | The script ran before the HTML was parsed | Use `type="module"` or `defer` |

---

## 14. Practical Application

### Project: Bike Repair Shop Job Board

Staff can add repair jobs, move them through stages, search, filter, delete and see totals. Data survives a page refresh.

| Concept | Where it appears |
|---|---|
| Enum | `JobStatus` |
| Union and literal types, tuples | `BikeType`, `Filter`, `summarize` |
| Interfaces, `readonly`, `?`, `extends` | `Entity`, `RepairJob` |
| Generics | `Store<T>`, `getElement<T>` |
| Utility types | `Omit`, `Partial`, `Pick`, `Readonly`, `Record` |
| Classes, callbacks | `Store`, `subscribe` |
| `unknown` and type guards | `isRepairJob` |
| `never` | `assertNever` |
| DOM, `instanceof`, `?.` | UI section |

### File structure

```text
repair-shop/
├── index.html
├── tsconfig.json
└── src/
    └── main.ts
```

### `tsconfig.json`

```json
{
  "compilerOptions": {
    "target": "es2022",
    "module": "esnext",
    "lib": ["es2022", "dom", "dom.iterable"],
    "strict": true,
    "rootDir": "src",
    "outDir": "dist",
    "noEmitOnError": true
  },
  "include": ["src"]
}
```

### `index.html`

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Repair Shop Job Board</title>
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body class="bg-light">
  <main class="container py-4">
    <h1 class="h3 mb-3">Repair Shop Job Board</h1>

    <form id="job-form" class="row g-2 mb-3">
      <div class="col-md-3">
        <input id="customer" class="form-control" placeholder="Customer name" required>
      </div>
      <div class="col-md-2">
        <select id="bike" class="form-select">
          <option value="road">Road</option>
          <option value="mountain">Mountain</option>
          <option value="city">City</option>
        </select>
      </div>
      <div class="col-md-3">
        <input id="problem" class="form-control" placeholder="Problem" required>
      </div>
      <div class="col-md-2">
        <input id="cost" type="number" min="0" class="form-control" placeholder="Cost (EGP)" required>
      </div>
      <div class="col-md-2">
        <button class="btn btn-primary w-100">Add job</button>
      </div>
    </form>

    <div class="row g-2 mb-3">
      <div class="col-md-8">
        <input id="search" type="search" class="form-control" placeholder="Search customer or problem">
      </div>
      <div class="col-md-4">
        <select id="filter" class="form-select">
          <option value="all">All statuses</option>
          <option value="waiting">Waiting</option>
          <option value="in-progress">In progress</option>
          <option value="ready">Ready</option>
        </select>
      </div>
    </div>

    <p id="summary" class="fw-semibold"></p>
    <ul id="job-list" class="list-group"></ul>
  </main>

  <!-- Module scripts run after the HTML is parsed -->
  <script type="module" src="dist/main.js"></script>
</body>
</html>
```

### `src/main.ts`

```ts
// ============ 1. Domain types ============

// String enum: readable values in localStorage
enum JobStatus {
  Waiting = "waiting",
  InProgress = "in-progress",
  Ready = "ready",
}

type BikeType = "road" | "mountain" | "city";
type Filter = JobStatus | "all";

// Every stored item needs an id that never changes
interface Entity {
  readonly id: string;
}

interface RepairJob extends Entity {
  customer: string;
  bike: BikeType;
  problem: string;
  cost: number;
  status: JobStatus;
  readonly createdAt: string; // ISO text, because JSON has no Date type
  finishedAt?: string;        // exists only after the job is ready
}

// What the form provides. The app fills in the rest.
type NewJob = Omit<RepairJob, "id" | "status" | "createdAt" | "finishedAt">;

// ============ 2. Runtime validation ============

// Saved data is "unknown" until checked
function isRepairJob(value: unknown): value is RepairJob {
  if (typeof value !== "object" || value === null) return false;
  // Partial + assertion lets us read properties, then we verify each one
  const job = value as Partial<RepairJob>;
  return (
    typeof job.id === "string" &&
    typeof job.customer === "string" &&
    isBikeType(job.bike) &&
    typeof job.problem === "string" &&
    typeof job.cost === "number" &&
    isStatus(job.status) &&
    typeof job.createdAt === "string"
  );
}

function isBikeType(value: unknown): value is BikeType {
  return value === "road" || value === "mountain" || value === "city";
}

function isStatus(value: unknown): value is JobStatus {
  return Object.values(JobStatus).some((status) => status === value);
}

// ============ 3. Generic data store ============

// T must have an id, so update and remove can find items
class Store<T extends Entity> {
  private items: T[];
  private listeners: (() => void)[] = [];

  constructor(
    private readonly key: string,
    isValid: (value: unknown) => value is T,
  ) {
    this.items = this.load(isValid);
  }

  // Readonly stops callers from editing items behind the store's back
  getAll(): readonly Readonly<T>[] {
    return this.items;
  }

  add(item: T): void {
    this.items = [...this.items, item];
    this.commit();
  }

  // Partial: send only the changed fields. The id cannot be changed.
  update(id: string, changes: Partial<Omit<T, "id">>): void {
    this.items = this.items.map((item) => (item.id === id ? { ...item, ...changes } : item));
    this.commit();
  }

  remove(id: string): void {
    this.items = this.items.filter((item) => item.id !== id);
    this.commit();
  }

  // Callback: the UI registers what to do after every change
  subscribe(listener: () => void): void {
    this.listeners.push(listener);
  }

  private commit(): void {
    localStorage.setItem(this.key, JSON.stringify(this.items));
    this.listeners.forEach((listener) => listener());
  }

  private load(isValid: (value: unknown) => value is T): T[] {
    try {
      const data: unknown = JSON.parse(localStorage.getItem(this.key) ?? "[]");
      return Array.isArray(data) ? data.filter(isValid) : [];
    } catch {
      return []; // corrupted JSON: start fresh
    }
  }
}

// ============ 4. Business logic ============

// Record: TypeScript errors if a status is missing
const STATUS_INFO: Record<JobStatus, { label: string; badge: string }> = {
  [JobStatus.Waiting]: { label: "Waiting", badge: "text-bg-secondary" },
  [JobStatus.InProgress]: { label: "In progress", badge: "text-bg-warning" },
  [JobStatus.Ready]: { label: "Ready", badge: "text-bg-success" },
};

function assertNever(value: never): never {
  throw new Error(`Unhandled value: ${String(value)}`);
}

// Returns the changes needed to move a job forward, or null if it is finished
function nextStep(status: JobStatus): Partial<Pick<RepairJob, "status" | "finishedAt">> | null {
  switch (status) {
    case JobStatus.Waiting:
      return { status: JobStatus.InProgress };
    case JobStatus.InProgress:
      return { status: JobStatus.Ready, finishedAt: new Date().toISOString() };
    case JobStatus.Ready:
      return null;
    default:
      return assertNever(status); // a new status must be handled above
  }
}

function filterJobs(jobs: readonly RepairJob[], filter: Filter, query: string): RepairJob[] {
  const text = query.trim().toLowerCase();
  return jobs.filter(
    (job) =>
      (filter === "all" || job.status === filter) &&
      `${job.customer} ${job.problem}`.toLowerCase().includes(text),
  );
}

// Tuple: two related numbers in a fixed order
function summarize(jobs: readonly RepairJob[]): [openJobs: number, totalValue: number] {
  const openJobs = jobs.filter((job) => job.status !== JobStatus.Ready).length;
  const totalValue = jobs.reduce((sum, job) => sum + job.cost, 0);
  return [openJobs, totalValue];
}

// ============ 5. DOM and UI ============

// Generic helper: proves the element exists AND has the right type
function getElement<T extends Element>(selector: string, type: new () => T): T {
  const element = document.querySelector(selector);
  if (!(element instanceof type)) {
    throw new Error(`Expected ${type.name} at "${selector}"`);
  }
  return element;
}

const form = getElement("#job-form", HTMLFormElement);
const customerInput = getElement("#customer", HTMLInputElement);
const bikeSelect = getElement("#bike", HTMLSelectElement);
const problemInput = getElement("#problem", HTMLInputElement);
const costInput = getElement("#cost", HTMLInputElement);
const searchInput = getElement("#search", HTMLInputElement);
const filterSelect = getElement("#filter", HTMLSelectElement);
const summaryText = getElement("#summary", HTMLParagraphElement);
const jobList = getElement("#job-list", HTMLUListElement);

const store = new Store<RepairJob>("repair-jobs", isRepairJob);

function createButton(text: string, style: string, action: string): HTMLButtonElement {
  const button = document.createElement("button"); // typed as HTMLButtonElement
  button.type = "button";
  button.className = `btn btn-sm ${style}`;
  button.textContent = text;
  button.dataset.action = action;
  return button;
}

function createJobItem(job: RepairJob): HTMLLIElement {
  const item = document.createElement("li");
  item.className = "list-group-item d-flex flex-wrap align-items-center gap-2";
  item.dataset.id = job.id;

  // textContent (not innerHTML) keeps user input from running as HTML
  const details = document.createElement("span");
  details.className = "me-auto";
  details.textContent = `${job.customer} · ${job.bike} · ${job.problem} · ${job.cost} EGP`;

  const badge = document.createElement("span");
  badge.className = `badge ${STATUS_INFO[job.status].badge}`;
  badge.textContent = STATUS_INFO[job.status].label;

  item.append(details, badge);
  if (job.status !== JobStatus.Ready) {
    item.append(createButton("Next stage", "btn-outline-primary", "advance"));
  }
  item.append(createButton("Delete", "btn-outline-danger", "delete"));
  return item;
}

function render(): void {
  const selected = filterSelect.value;
  const filter: Filter = isStatus(selected) ? selected : "all"; // checked, not asserted

  const visible = filterJobs(store.getAll(), filter, searchInput.value);
  jobList.replaceChildren(...visible.map(createJobItem));

  const [openJobs, totalValue] = summarize(store.getAll());
  summaryText.textContent = `Open jobs: ${openJobs} · Total value: ${totalValue} EGP`;
}

// ============ 6. Events ============

form.addEventListener("submit", (event) => {
  event.preventDefault();

  const bike = bikeSelect.value;
  const input: NewJob = {
    customer: customerInput.value.trim(),
    bike: isBikeType(bike) ? bike : "city",
    problem: problemInput.value.trim(),
    cost: costInput.valueAsNumber,
  };

  // "required" in HTML still accepts spaces only, so check again
  if (!input.customer || !input.problem || !(input.cost >= 0)) return;

  store.add({
    ...input,
    id: crypto.randomUUID(),
    status: JobStatus.Waiting,
    createdAt: new Date().toISOString(),
  });
  form.reset();
});

// Event delegation: one listener handles every button in the list
jobList.addEventListener("click", (event) => {
  const target = event.target;
  if (!(target instanceof HTMLButtonElement)) return;

  const id = target.closest("li")?.dataset.id;
  const job = store.getAll().find((item) => item.id === id);
  if (!job) return;

  if (target.dataset.action === "delete") {
    store.remove(job.id);
    return;
  }

  const changes = nextStep(job.status);
  if (changes) store.update(job.id, changes);
});

searchInput.addEventListener("input", render);
filterSelect.addEventListener("change", render);

store.subscribe(render); // redraw after every data change
render();                // first draw
```

### Run it

```bash
cd repair-shop
npm init -y
npm install -D typescript
npx tsc              # creates dist/main.js
npx serve .          # then open the address it prints
```

> Open the page through a local server (`npx serve` or the VS Code Live Server extension). Browsers block module scripts opened directly from disk.

### Practice challenges

1. Add a `Delivered` status. Follow the compiler errors to find every place that must change.
2. Add an "Edit cost" button that uses `store.update`.
3. Reuse `Store<T>` for a `Customer` interface without changing the class.
4. Replace `JobStatus` with an `as const` object (see section 11).
5. Sort the list by `createdAt` with a generic `sortBy` function.

---

## Quick Recap of Good Habits

- Keep `strict` mode on.
- Let inference work, and annotate parameters and public boundaries.
- Prefer `unknown` to `any`.
- Check outside data (APIs, storage, forms) at runtime.
- Prefer narrowing to `as` and `!`.
- Derive types with utility types instead of copying them.
