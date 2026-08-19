# Transpilation Report

## 1. Transpilation

### Definition

A transpilation is the process of converting source code from one programming language or version to another programming language or version at same level of abstraction.

In JavaScript, transpilation means conversion of modern javascript to another version of javascript that can be understood by a particular targeting environment.

**For example**
A developer write the program using arrow function i.e.:
```javascript
const add = (a,b) =>  a + b;
```
But the transpiler converts this to older javascript methode. i.e. :
```javascript
var add = function (a , b) {
    return a + b;
}
```

### Transpilor

A transpilor is a software that performs the transpilation.

A transpilor does not executes the code. It reads the original source code , transforms the code according to need and regenerate the source code with changes.

For JavaScript, the transpilor does :
**Modern JavaScript -> Older Version of Java Script**

Typescript Transpilor :
**TypeScript -> JavaScript**

### Difference between compilation and transpilation 

A ***compilor*** converts the source code or you can say high level language to machine language but the ***transpilor*** transforms the source code to another source code with the same level of abstraction not in the machine language.
A transpilor is a specific type of compilor that converts source code to another source code.

#### Compilor 
**Source code -> compilor -> Machine language**
#### Transpilor
**Source code -> Transiplor -> Other Source code**

## 2. Why Transpilation exists?

1. Transpilation is needed because JavaScript gets new features with time and developers most likely use the modern JavaScript but the old browsers does not understand modern JavaScript.

2. Another reason for need of transpilation is TypeScript. Browsers do not understand TypeScript. TypeScript includes annotations but browsers do not undertand them.

- Transpilation helps to overcome these problems. It converts the modern JavaScript and Typescript to older version or according to targeted environment.

## 3. Working of Transpilor

A transpilor reads the source code written by developer and analyze the code and understands how its different parts are related.The transpilor does not just reads the code as a collection of chracters.It identifies every single thing in every statemtment of code.After reading and analyzing the code, the transpilor creates and **AST (Abstract Syntax Tree)**.An AST is tree like structure that represents the meaning of every single block of code.The transpilor examines the AST  and checks what changes are needed according to targeted environment and transforms the AST according to changes. when the AST is transformed, the transpilor generated the new source code according to new AST.

**Source code -> Read and Parse -> AST -> Transformation -> New source code**

## 4. Proof 

#### Example 1 

`BABEL` 
**Input**
```javascript
const add = (a, b) => a + b;
```
**Babel Output**
```javascript
var add = function add(a, b) {
  return a + b;
};
```
**Explaination**

The original input uses arrow function that is allowed in modern javascript. 
In this Babel output,the arrow function is changed to normal function and it has also changed the **const** to **var**.the expression ``` a + b ``` is changed into **return** statement inside the generated function
This transformation is useful because old browsers do not understand modern javascript arrow function and after transpilation the purpose of the function is not changes(same level of abstraction).

#### Example 2

`TypeScript`
**Input**
```typescript
function greet(name: string): string {
    return "Hello " + name;
}
```
**Output**
```javascript
"use strict";
function greet(name) {
    return "Hello " + name;
}
```

**Explaination**

The original code is in typrscript because it contains annotations such as  ``` name : string ``` and ```: string ``` .These tells that name parameter and return values are strings. when it is transpiled the annotations were removed.because javascript does not need these typescript annotations to execute the function because javascript detemines the type of value at runtime.

## 5. Source Maps 

A source map acts as a map between two version of codes.when a developer write a code and after transpilation according to browser there are chances of losing the developer code so the source map keep a connection between both versions of source code and if there are any errors or developer want to change to his code he can get his code not the transpiled code but the browser will use the transpiled code.
**Original code <-> Source map <-> Generated code**

## 6. Transpilation and Minification 

Minification and Transpilation are two different processes.
Minification is the process in which code size is reducedso it can load faster.It removes extra things like extra spaces , extra lines and comments etc.The code will be shrinked after minification.So basically we can say minification is shrinking. Whereas in Transpilation we do not rduce the size the size of code. we convert one high level language code to another high level language. The main focus of transpilation is **transformation** according to targeted environment not shrinking the code. it is not compulsory that after transpilation code will must be shrinked it will also become larger than previous code.
The similarity between minification and transpilation is tha working of code remains same after both process. The resulting code may look very different but it works the same as before.

## Sources

- TypeScript Playground  https://www.typescriptlang.org/play/
- Babel REPL  https://babeljs.io/repl/
- https://www.typescriptlang.org/docs/handbook/intro.htm
- https://babel.dev/docs/
- https://chatgpt.com/
- https://chat.deepseek.com/