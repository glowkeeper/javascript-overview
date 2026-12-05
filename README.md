# An Overview of JavaScript

This is a tour of JavaScript for people who can already program in another language. It explains what
the language is, how its main ideas fit together, and where it might surprise you. It won't teach you
everything, but it should leave you knowing what there is to learn.

It is adapted from [Learn X in Y minutes, Where X=javascript](https://learnxinyminutes.com/javascript/)
(see [Attribution and Licence](#attribution-and-licence)).

## Table of Contents

- [What is JavaScript?](#what-is-javascript)
- [The Basics](#the-basics)
- [Values, Types and Operators](#values-types-and-operators)
- [Variables and Scope](#variables-and-scope)
- [Logic and Control Structures](#logic-and-control-structures)
- [Functions and Closures](#functions-and-closures)
- [Objects and `this`](#objects-and-this)
- [Arrays and Other Collections](#arrays-and-other-collections)
- [Prototypes and Classes](#prototypes-and-classes)
- [Handling Errors](#handling-errors)
- [Asynchronous JavaScript](#asynchronous-javascript)
- [Modules](#modules)
- [A Few More Things](#a-few-more-things)
- [Where to Go Next](#where-to-go-next)
- [Attribution and Licence](#attribution-and-licence)

## What is JavaScript?

JavaScript was created by Brendan Eich at Netscape in 1995 as a scripting language for web pages. It
has since spread to servers, command-line tools, desktop apps and plenty else. Despite the name, it is
not closely related to Java, although its C-like syntax will look familiar if you know Java or C.

It helps to separate two things:

- **The language** is standardised as [ECMAScript](https://tc39.es/ecma262/), with a new edition each year.
  A big update in 2015, known as ES6 or ES2015, introduced much of what makes modern JavaScript pleasant.
- **The environment** it runs in provides everything else. Browsers give you the
  [DOM](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model) for working with web pages.
  [Node.js](https://nodejs.org/) gives you access to files, networks and processes.

JavaScript is dynamically typed, treats functions as values, and builds its objects on prototypes. It
runs your code on a single thread (unless you ask for more), and relies on asynchronous programming to
avoid waiting around.

The quickest way to try the examples below is to open your browser's developer console, or to install
Node.js and type `node`.

## The Basics

```js
// Single-line comments start with two slashes.

/* Multiline comments start with slash-star,
and end with star-slash */

/**
* This doc' uses the common convention of starting multi-line
* comments with slash-star-star
* Then the comments themselves are on lines beginning with star
* And the last line ends with star-star-slash
**/

// console.log prints things, which is handy for seeing what's going on
console.log("Hello, world");

// Statements can be terminated by ;
console.log("with a semicolon");

// But they don't have to be, as semicolons are normally inserted automatically
console.log("without a semicolon")

/**
* Automatic semicolon insertion doesn't happen at every newline, though. For
* example, a line starting with ( or [ may be treated as a continuation of the
* line before. Hence, this overview uses semicolons.
**/
```

## Values, Types and Operators

JavaScript has a small set of primitive types: `number`, `bigint`, `string`, `boolean`, `undefined`,
`null` and `symbol`. Everything else is an object.

### Numbers

```js
/**
* Most numbers are of type number, which is a 64-bit IEEE 754 double.
* There's no separate integer type. Integers are exact up to about 9✕10¹⁵
* (see Number.MAX_SAFE_INTEGER).
**/
3; // = 3
1.5; // = 1.5

// Some basic arithmetic works as you'd expect.
1 + 1; // = 2
8 - 1; // = 7
10 * 2; // = 20
35 / 5; // = 7
2 ** 10; // = 1024

// Including uneven division.
5 / 2; // = 2.5

// And the remainder operator.
10 % 2; // = 0
30 % 4; // = 2
18.5 % 7; // = 4.5

// But because of floating point precision, some arithmetic expressions might
// not do what you expect
0.1 + 0.2; // = 0.30000000000000004

// For really big integers there's BigInt, written with a trailing n
2n ** 64n; // = 18446744073709551616n

/**
* Bitwise operations also work; when you perform a bitwise operation on a
* number, it is first converted to a 32-bit integer.
**/
1 << 2; // = 4

// Precedence is enforced with brackets.
(1 + 3) * 2; // = 8

// There are three special values that aren't ordinary numbers:
1 / 0; // = Infinity
-1 / 0; // = -Infinity
0 / 0; // = NaN

// NaN stands for 'Not a Number', and it isn't even equal to itself
NaN === NaN; // = false
Number.isNaN(0 / 0); // = true
```

### Strings

```js
// Strings are created with ' or ".
'abc';
"Hello, world";

// Strings are concatenated with +
"Hello " + "world!"; // = "Hello world!"

// ... which works with more than just strings
"1, 2, " + 3; // = "1, 2, 3"
"Hello " + ["world", "!"]; // = "Hello world,!"

/**
* Template literals use backticks. They can include expressions and span several
* lines, and are usually tidier than concatenation.
**/
const planet = "Mars";
`Hello ${planet}, 1 + 1 is ${1 + 1}`; // = "Hello Mars, 1 + 1 is 2"

// Strings are compared with < and >
"a" < "b"; // = true

// You can access characters in a string with square brackets
"This is a string"[0]; // = "T"

// ...or use slice to get larger pieces.
"Hello world".slice(0, 5); // = "Hello"

// length is a property, so don't use ().
"Hello".length; // = 5

// Strings are immutable, so methods return new strings
"hello".toUpperCase(); // = "HELLO"
```

### Booleans, Equality and Coercion

```js
// There's a boolean type.
true;
false;

// Negation uses the ! symbol
!true; // = false
!false; // = true

// Equality is ===
1 === 1; // = true
2 === 1; // = false

// Inequality is !==
1 !== 1; // = false
2 !== 1; // = true

// More comparisons
1 < 10; // = true
1 > 10; // = false
2 <= 2; // = true
2 >= 2; // = true

// Type coercion is performed for comparisons with double equals...
"5" == 5; // = true
null == undefined; // = true

// ...but not with triple equals (hence, prefer ===)
"5" === 5; // = false
null === undefined; // = false

// Coercion happens elsewhere too, which can result in some weird behaviour
13 + !0; // = 14
"13" + !0; // = "13true"

/**
* false, null, undefined, NaN, 0, -0, 0n and "" are falsy; everything else is
* truthy. Note that 0 is falsy and "0" is truthy, even though 0 == "0".
**/
Boolean(0); // = false
Boolean("0"); // = true
```

### Nothing, and Finding Out What Something Is

```js
// There's both null and undefined.
null;      // used to indicate a deliberate non-value
undefined; // used to indicate a value is not currently present (although
           // `undefined` is actually a value itself)

// typeof tells you the type of a value
typeof 42; // = "number"
typeof "hi"; // = "string"
typeof undefined; // = "undefined"
typeof {}; // = "object"
typeof console.log; // = "function"

// ...with a couple of historical oddities
typeof null; // = "object"
typeof []; // = "object"

// So use these instead where it matters
Array.isArray([]); // = true
new Date() instanceof Date; // = true
```

## Variables and Scope

```js
/**
* Variables are declared with the let or const keyword.
* JavaScript is dynamically typed, so you don't need to specify type.
* Assignment uses a single = character.
**/

// let variables can be reassigned
let someVar = 5;
someVar = 10;

// const variables cannot be reassigned
const author = "Steve";
// author = "Billy"; // TypeError

/**
* However, const does not mean the value it holds is immutable — just that the
* variable identifier cannot be reassigned. This has implications for arrays and
* objects, because their contents can still be altered. Hence, it is often
* correct to declare an array or an object const, even though the contents
* themselves might change.
**/
const friends = ["Steve", "Andy", "James"];
friends[2] = "Nathan"; // you can do this

// Variables declared without being assigned to are set to undefined.
let notYet;
notYet; // = undefined

// If you want to declare a couple of variables, then you could use a comma
// separator
let first = 2, second = 4;

// There's shorthand for performing maths operations on variables:
someVar += 10; // equivalent to someVar = someVar + 10; someVar is 20 now
someVar *= 10; // now someVar is 200

// and an even-shorter-hand for adding or subtracting 1
someVar++; // now someVar is 201
someVar--; // back to 200

// let and const are scoped to the enclosing block
if (true) {
    const secret = 42;
}
typeof secret; // = "undefined"

/**
* There's also var, which you'll see in older code. It is scoped to the
* enclosing function (or is global, at the top level of a script) and ignores
* blocks.
**/
if (true) {
    var leaky = 42;
}
leaky; // = 42

/**
* Declarations are 'hoisted', meaning JavaScript knows about them from the start
* of their scope. A var is undefined until assigned. A let or const can't be
* touched at all before its declaration; that region is called the 'temporal
* dead zone', and using it is a ReferenceError.
**/

/**
* In old-style 'sloppy mode', assigning to an undeclared name silently creates a
* global variable, which is probably not what you want. In 'strict mode' it's an
* error. Modules and class bodies are always strict; in other files you can opt
* in by writing "use strict" at the top.
**/
```

## Logic and Control Structures

```js
// The if structure works as you'd expect.
const count = 1;
if (count === 3) {
    // evaluated if count is 3
} else if (count === 4) {
    // evaluated if count is 4
} else {
    // evaluated if it's not either 3 or 4
}

// As does while.
let n = 0;
while (n < 3) {
    n++;
}

// Do-while loops are like while loops, except they always run at least once.
let roll;
do {
    roll = Math.ceil(Math.random() * 6);
} while (roll !== 6);

/**
* The for loop is the same as C and Java:
* initialisation; continue condition; iteration.
**/
for (let i = 0; i < 5; i++) {
    // will run 5 times
}

// break leaves a loop, and continue skips to the next iteration
let digits = "";
for (let i = 0; i < 10; i++) {
    if (i === 1) continue;
    if (i === 5) break;
    digits += i;
}
digits; // = "0234"

// Using break with a label lets you jump out of nested loops
outer:
for (let i = 0; i < 10; i++) {
    for (let j = 0; j < 10; j++) {
        if (i === 5 && j === 5) {
            break outer;
        }
    }
}

/**
* The for/of statement iterates over the values of anything iterable
* (including String, Array, Map, Set, and your own iterables).
**/
let myPets = "";
for (const pet of ["cat", "dog", "hamster", "hedgehog"]) {
    myPets += pet + " ";
}
myPets; // = "cat dog hamster hedgehog "

// The for/in statement iterates over an object's property names, including
// inherited ones
const person = { fname: "Paul", lname: "Ken", age: 18 };
let description = "";
for (const key in person) {
    description += person[key] + " ";
}
description; // = "Paul Ken 18 "

// && is logical and, || is logical or
const house = { size: "big", colour: "blue" };
if (house.size === "big" && house.colour === "blue") {
    house.contains = "bear";
}

/**
* && and || 'short circuit': the right-hand side is only evaluated if it's
* needed. They return one of their operands, so || has long been used to set
* default values. However, it replaces every falsy value. The ?? operator only
* replaces null and undefined.
**/
const volume = 0;
volume || 11; // = 11
volume ?? 11; // = 0

// For choosing between two values there's the ternary operator
volume > 0 ? "noisy" : "quiet"; // = "quiet"

/**
* The switch statement checks for equality with ===. Use break after each case
* or the cases after the matching one will be executed too.
**/
const grade = "B";
switch (grade) {
    case "A":
        console.log("Brilliant");
        break;
    case "B":
        console.log("Not bad");
        break;
    case "C":
        console.log("You can do better");
        break;
    default:
        console.log("Oh dear");
        break;
}
```

## Functions and Closures

Functions are values. You can store them in variables, pass them to other functions and return them,
and much of JavaScript's style follows from that.

```js
// Functions can be declared with the function keyword.
function shout(thing) {
    return thing.toUpperCase();
}
shout("foo"); // = "FOO"

/**
* Note that the value to be returned must start on the same line as the return
* keyword, otherwise you'll always return undefined due to automatic semicolon
* insertion.
**/

// ES6 introduced 'arrow functions', a shorter syntax
const isEven = (number) => {
    return number % 2 === 0;
};
isEven(7); // = false

// If the body is a single expression, you can drop the braces and the return
const square = (x) => x * x;
square(4); // = 16

/**
* Function declarations are hoisted, so they can be called before they appear.
* Functions assigned to const or let can't be.
**/
early(); // = "I work"
function early() {
    return "I work";
}

// Parameters can have defaults
const greet = (name = "stranger") => `Hello, ${name}`;
greet(); // = "Hello, stranger"

// ...and ... gathers up any number of arguments into an array
const total = (...numbers) => numbers.reduce((sum, x) => sum + x, 0);
total(1, 2, 3); // = 6

// Passing too few or too many arguments isn't an error
square(3, "ignored"); // = 9

/**
* Functions can be passed to other functions. For example, setTimeout calls a
* function later. (setTimeout isn't part of the language itself; it is provided
* by browsers and Node.js.)
**/
function wakeUp() {
    console.log("this is printed about a second later");
}
setTimeout(wakeUp, 1000);

// Functions don't need a name - you can write one directly into the arguments
// of another
setTimeout(() => {
    console.log("so is this");
}, 1000);

/**
* One of JavaScript's most powerful features is closures. If a function is
* defined inside another function, the inner function has access to all the
* outer function's variables, even after the outer function exits.
**/
function sayHelloLater(name) {
    const message = `Hello, ${name}!`;

    function inner() {
        console.log(message);
    }

    setTimeout(inner, 1000);
    // sayHelloLater exits immediately, but inner has 'closed over' message,
    // so it still has access to it when it is finally called
}
sayHelloLater("Adam"); // prints "Hello, Adam!" about a second later

// Closures are also a neat way of keeping state private
function makeCounter() {
    let count = 0;
    return () => ++count;
}
const counter = makeCounter();
counter(); // = 1
counter(); // = 2
```

## Objects and `this`

Objects are collections of properties, each pairing a key with a value. In JavaScript, they serve both
as simple records and as the building blocks of object-oriented programming.

```js
// Keys are strings (or symbols), but quotes aren't needed if they're valid
// identifiers
const myObj = { myKey: "myValue", "my other key": 4 };

// Properties can be accessed using the subscript syntax,
myObj["my other key"]; // = 4

// ... or using the dot syntax, provided the key is a valid identifier.
myObj.myKey; // = "myValue"

// Values can be changed and new keys added.
myObj.myThirdKey = true;

// If you try to access a value that's not set, you'll get undefined.
myObj.myFourthKey; // = undefined

// ...but going a step further is an error, unless you use 'optional chaining'
myObj.myFourthKey?.deeper; // = undefined

// If a variable has the same name as the key, you only need to write it once
const city = "Madrid";
const place = { city, country: "Spain" };

// 'Destructuring' pulls values out of objects (and arrays) into variables
const { country } = place;
country; // = "Spain"
// Arrays are destructured by position. A default covers a missing value
const [gold, silver = "nobody"] = ["Andy"];
gold; // = "Andy"
silver; // = "nobody": no second element, so use the default
const [winner, runnerUp = "nobody"] = ["Andy", "James"];
runnerUp; // = "James": the default is ignored

// 'Spread' copies properties into a new object (a shallow copy)
const moved = { ...place, city: "Seville" };
moved.city; // = "Seville"
place.city; // = "Madrid"

// Shallow means that nested objects and arrays are shared, not copied
const trip = { sights: ["Prado"] };
const sameSights = { ...trip };
sameSights.sights.push("Retiro");
trip.sights.length; // = 2

// structuredClone makes a deep copy (though it can't copy functions)
const deep = structuredClone(trip);
deep.sights.push("Palace");
trip.sights.length; // = 2

// Objects are compared by identity, not contents
({}) === ({}); // = false

```

### Understanding `this`

If you haven't used an object-oriented language, here is the idea. A function stored in an object is
called a *method*, and it usually needs to work with that object's other properties. The keyword
`this` is how it refers to them. When you call `greeter.myFunc()`, `this` inside `myFunc` is
`greeter`, the object before the dot.

If you know Java or C#, beware: JavaScript doesn't put an object's properties in scope inside its
methods. A bare name such as `myString` is looked up as an ordinary variable, in the function, then
its surrounding scopes, then the globals. To get the property, you must write `this.myString`.

```js
const greeter = {
    myString: "Hello world!",
    myFunc() {
        return this.myString;
    },
};
greeter.myFunc(); // = "Hello world!"

/**
* What this refers to depends on how a function is called, not where it's
* defined. Detach a method from its object and this is lost. In strict mode it's
* undefined, so the call below throws a TypeError. (In sloppy mode it's the
* global object.)
**/
const detached = greeter.myFunc;
// detached(); // TypeError

// You can fix this to an object permanently using bind
const bound = greeter.myFunc.bind(greeter);
bound(); // = "Hello world!"

// ...or just for one call, using call or apply
function addTo(suffix) {
    return this.myString + suffix;
}
addTo.call(greeter, " And Hello Moon!"); // = "Hello world! And Hello Moon!"
addTo.apply(greeter, [" And Hello Sun!"]); // = "Hello world! And Hello Sun!"

/**
* Arrow functions are different: they have no this of their own, and use the one
* from the surrounding code. That makes them handy for callbacks inside methods,
* and a poor choice for methods themselves.
**/
const team = {
    name: "Reds",
    players: ["Andy", "James"],
    squad() {
        // this is required: a bare players would be a ReferenceError
        return this.players.map((p) => `${p} (${this.name})`);
    },
    teamSheet() {
        // or destructure, so that this is only needed once
        const { players, name } = this;
        return players.map((p) => `${p} (${name})`);
    },
};
team.squad()[0]; // = "Andy (Reds)"
team.teamSheet()[1]; // = "James (Reds)"
```

## Arrays and Other Collections

### Arrays

```js
// Arrays are ordered lists of values of any type.
const myArray = ["Hello", 45, true];

// Array indices start at zero (unfortunately).
myArray[0]; // = "Hello"

// at() also accepts negative numbers, which count back from the end
myArray.at(-1); // = true: the last element
myArray[-1]; // = undefined: square brackets can't do this

// Arrays are mutable and of variable length.
myArray.push("World");
myArray.length; // = 4

// Add or remove elements at either end
myArray.unshift(3); // add to the front
myArray.shift(); // = 3
myArray.push(3); // add to the back
myArray.pop(); // = 3

const mixed = [32, false, "js", 12, 56, 90];

// Join the elements into a string
mixed.join(";"); // = "32;false;js;12;56;90"

// slice copies part of an array, from index 1 (included) to 4 (excluded)
mixed.slice(1, 4).join(); // = "false,js,12"

// splice changes the array itself: here, removing 4 elements from index 2
mixed.splice(2, 4).join(); // = "js,12,56,90"
mixed.length; // = 2

// Spread works on arrays too
[0, ...[1, 2], 3].length; // = 4
```

Much of everyday JavaScript consists of passing small functions to array methods instead of writing loops.

```js
const numbers = [5, 1, 10, 2];

numbers.map((x) => x * 2).join(); // = "10,2,20,4"
numbers.filter((x) => x > 2).join(); // = "5,10"
numbers.reduce((sum, x) => sum + x, 0); // = 18
numbers.find((x) => x > 4); // = 5
numbers.some((x) => x > 9); // = true
numbers.every((x) => x > 1); // = false
numbers.includes(10); // = true
numbers.forEach((x) => console.log(x));

/**
* Beware: by default, sort compares elements as strings. Pass a comparison
* function for numbers. sort also changes the array itself, whereas toSorted
* returns a sorted copy.
**/
numbers.toSorted().join(); // = "1,10,2,5"
numbers.toSorted((a, b) => a - b).join(); // = "1,2,5,10"
numbers.join(); // = "5,1,10,2"
```

### Maps, Sets and JSON

```js
// A Map is a dictionary whose keys can be of any type, and which knows its size
const ages = new Map([["Andy", 30]]);
ages.set("James", 25);
ages.get("James"); // = 25
ages.has("Nathan"); // = false
ages.size; // = 2

// A Set holds unique values
const unique = new Set([1, 2, 2, 3]);
unique.size; // = 3
unique.has(2); // = true

// Object.keys, Object.values and Object.entries turn objects into arrays
const scores = { andy: 3, james: 5 };
for (const [name, score] of Object.entries(scores)) {
    console.log(`${name}: ${score}`);
}

/**
* JSON is a text format for data, based on JavaScript's literal syntax. It is
* stricter: keys need double quotes, and there are no functions, comments or
* undefined.
**/
const text = JSON.stringify(scores);
text; // = '{"andy":3,"james":5}'
JSON.parse(text).james; // = 5
```

## Prototypes and Classes

Where many languages build objects from classes, JavaScript links objects to other objects. Each object
has a hidden link to its *prototype*. If you ask for a property the object doesn't have, JavaScript
looks at the prototype, then the prototype's prototype, and so on. This is the *prototype chain*. If the
end is reached without finding anything, you get `undefined`.

```js
// Object.create makes a new object with the prototype you give it
const personPrototype = {
    greet() {
        return "hello!";
    },
};
const carl = Object.create(personPrototype);
carl.greet(); // = "hello!"
Object.getPrototypeOf(carl) === personPrototype; // = true
Object.hasOwn(carl, "greet"); // = false

/**
* A constructor is a function called with the new operator. The new object's
* prototype is taken from the constructor's prototype property.
**/
function Graph() {
    this.vertices = [];
}
Graph.prototype.addVertex = function (v) {
    this.vertices.push(v);
};
const g = new Graph();
g.addVertex("A");
g.vertices[0]; // = "A"

// You can extend built-in prototypes too, although this is frowned upon
Array.prototype.doubleUp = function () {
    return this.flatMap((element) => [element, element]);
};
[1, 2].doubleUp().join(); // = "1,1,2,2"
```

ES6 introduced the `class` keyword. It gives a familiar way to write all this, and is what you'll
usually see today. Underneath, it is still prototypes.

```js
class Person {
    name;

    // The constructor method sets up a new object. A class can only have one.
    constructor(name) {
        this.name = name;
    }

    introduceSelf() {
        return `Hi! I'm ${this.name}`;
    }
}

new Person("Steve").introduceSelf(); // = "Hi! I'm Steve"

// A subclass inherits from its parent, adding or redefining what it needs to
class Student extends Person {
    #year; // names starting with # are private

    constructor(name, year) {
        super(name);
        this.#year = year;
    }

    introduceSelf() {
        return `${super.introduceSelf()}, and I'm in year ${this.#year}`;
    }

    // A getter looks like a property from the outside
    get canStudyMonads() {
        return this.#year > 1;
    }

    // static members belong to the class itself
    static fresher(name) {
        return new Student(name, 1);
    }
}

const nathan = new Student("Nathan", 2);
nathan.introduceSelf(); // = "Hi! I'm Nathan, and I'm in year 2"
nathan.canStudyMonads; // = true
Student.fresher("Andy").canStudyMonads; // = false
nathan instanceof Person; // = true

// Unlike function declarations, classes can't be used before they're defined
// new Rectangle(); // ReferenceError
class Rectangle {}
```

## Handling Errors

```js
// throw raises an exception, and try/catch handles it
function divide(a, b) {
    if (b === 0) {
        throw new RangeError("Cannot divide by zero");
    }
    return a / b;
}

try {
    divide(1, 0);
} catch (error) {
    // prints "RangeError: Cannot divide by zero"
    console.log(`${error.name}: ${error.message}`);
} finally {
    console.log("this runs either way");
}

// You can define your own kinds of error
class ConfigError extends Error {
    name = "ConfigError";
}

// ...and wrap one error in another without losing the original
function loadConfig(text) {
    try {
        return JSON.parse(text);
    } catch (error) {
        throw new ConfigError("Bad configuration", { cause: error });
    }
}

try {
    loadConfig("not json");
} catch (error) {
    // catch gets everything, so check for what you expect and re-throw the rest
    if (!(error instanceof ConfigError)) throw error;
    console.log(error.cause.name); // SyntaxError
}

/**
* Not everything that goes wrong throws. We've seen that 1 / 0 is Infinity,
* and that a missing property is just undefined.
**/
```

## Asynchronous JavaScript

Your JavaScript normally runs on one thread. If it stopped to wait for a network reply, nothing else
could happen, and a web page would freeze. So slow operations are started, and your code carries on.
When a result is ready, a function of yours is queued to deal with it. The *event loop* runs these
queued functions one at a time, whenever the current code has finished.

```js
console.log("first");
setTimeout(() => console.log("fourth"), 0);
// promises jump ahead of timers
Promise.resolve().then(() => console.log("third"));
console.log("second");
```

### Callbacks and Promises

The original approach was to pass in a *callback* to be called later, as with `setTimeout`. Chaining
many of these leads to deeply nested code. A **promise** is tidier: it is an object standing for a result
that isn't there yet. It is *pending* until it is either *fulfilled* with a value or *rejected* with an error.

```js
// Here's a promise-based wrapper around setTimeout
const wait = (ms, value) =>
    new Promise((resolve) => setTimeout(() => resolve(value), ms));

// then handles the value, catch handles errors, and each returns a new promise
wait(100, 2)
    .then((x) => x * 10)
    .then((x) => console.log(x)) // 20
    .catch((error) => console.error(error))
    .finally(() => console.log("done"));
```

### async and await

`async` and `await` let you write promise-based code that reads from top to bottom. An `async` function
always returns a promise. `await` pauses that function, but nothing else, until a promise settles.

```js
const wait = (ms, value) =>
    new Promise((resolve) => setTimeout(() => resolve(value), ms));

async function oneAfterAnother() {
    const a = await wait(100, 1);
    const b = await wait(100, 2); // starts only once a has arrived
    return a + b;
}

async function together() {
    // both start at once, so this takes about half as long
    const [a, b] = await Promise.all([wait(100, 1), wait(100, 2)]);
    return a + b;
}

// A rejected promise becomes an exception at the await, so try/catch works
async function careful() {
    try {
        await Promise.reject(new Error("no luck"));
    } catch (error) {
        return error.message;
    }
}

// await can be used inside async functions, and at the top level of modules
console.log(await oneAfterAnother()); // 3
console.log(await together()); // 3
console.log(await careful()); // no luck
```

A common real-world example is fetching data over the network using `fetch`, which is available in
browsers and recent versions of Node.js.

```js
async function getRepo() {
    const response = await fetch("https://api.github.com/repos/nodejs/node");
    // fetch only rejects if the request itself fails, so check the status too
    if (!response.ok) {
        throw new Error(`HTTP ${response.status}`);
    }
    return response.json();
}

try {
    const repo = await getRepo();
    console.log(repo.full_name);
} catch (error) {
    console.error(error.message);
}
```

## Modules

Programs are split into modules: files that choose what to share. This is the standard syntax, known
as *ES modules*.

```js
// maths.js
export const PI = 3.14159;
export function area(r) {
    return PI * r ** 2;
}
export default function describe() {
    return "Some handy maths";
}
```

```js
// main.js
import describe, { PI, area } from "./maths.js";

console.log(describe(), PI, area(2));

// Modules can also be loaded on demand
const maths = await import("./maths.js");
console.log(maths.area(1));
```

In a browser, load the entry point with `<script type="module" src="main.js"></script>`. In Node.js,
add `"type": "module"` to your `package.json`, or use the `.mjs` file extension.

You will also meet Node's older system, *CommonJS*, which uses `require("./maths")` and `module.exports`.

Other people's code is usually installed as *packages* from the [npm registry](https://www.npmjs.com/),
using `npm` or a similar tool.

## A Few More Things

```js
/**
* Generators are functions that can pause, producing a series of values on
* demand. What they return is iterable, so works with for/of and spread.
**/
function* countTo(limit) {
    for (let i = 1; i <= limit; i++) {
        yield i;
    }
}
[...countTo(3)].join(); // = "1,2,3"

// Regular expressions have their own literal syntax
/\d+/.test("room 101"); // = true
"room 101".match(/\d+/)[0]; // = "101"
"a-b-c".replaceAll("-", "+"); // = "a+b+c"

/**
* Dates are handled by the Date object, which has some quirks: for example,
* months are numbered from zero. The newer Temporal API aims to do better, but
* check that your environment supports it.
**/
new Date(2026, 0, 31).getMonth(); // = 0

// The built-in Intl object formats numbers and dates for different locales
new Intl.NumberFormat("en-GB").format(1234567); // = "1,234,567"
```

## Where to Go Next

- [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript) is the reference to keep open
- [The Modern JavaScript Tutorial](https://javascript.info/) covers both the language and the browser in depth
- [Eloquent JavaScript](https://eloquentjavascript.net/) by Marijn Haverbeke is an excellent book, free to read online
- [The DOM](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model) is where to start with web pages
- [Node.js Learn](https://nodejs.org/en/learn) is where to start outside the browser
- [TypeScript](https://www.typescriptlang.org/) adds static types to JavaScript, and is widely used on larger projects.
  [An Overview of TypeScript](https://github.com/glowkeeper/typescript-overview) carries on from here
- [React](https://react.dev/) is a library for building user interfaces.
  [An Overview of React](https://github.com/glowkeeper/react-overview) carries on from here

## Attribution and Licence

This overview is adapted from
[Learn X in Y minutes, Where X=javascript](https://learnxinyminutes.com/javascript/)
([source](https://github.com/adambard/learnxinyminutes-docs/blob/master/javascript.md)),
by Leigh Brenecki, Ariel Krakowski and other contributors, which is licensed under
[Creative Commons Attribution-ShareAlike 3.0 Unported](https://creativecommons.org/licenses/by-sa/3.0/).

Changes from the original include restructuring it as an overview, adding explanatory text, updating
and correcting examples, and adding new material. This adaptation is licensed under the same
[CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/) licence.
