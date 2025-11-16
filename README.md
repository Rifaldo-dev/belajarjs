<h1 align="center">Belajar Javascript</h1>

## Yang Dibutuhkan

- Node.js
- IDE VS Code
- Terminal

# Day 1

Menampilkan teks hello world pada javascript

```javascript
console.log("Hello World");
```

![Penjelasan console.log](/image/penjelasancl.png)

Output: Hello World

![hello world](/image/day1.png)

# Day 2

Pengenalan variabel dalam JavaScript. Ada tiga cara untuk mendeklarasikan variabel: `var`, `let`, dan `const`.


## var

`var` adalah cara lama untuk mendeklarasikan variabel. Variabel yang dideklarasikan dengan `var` memiliki scope function atau global.

```javascript
var nama = "rifaldo";
console.log(nama); // Output: rifaldo
```
![Penjelasan variabel](/image/var.png)

## let

`let` diperkenalkan di ES6. Variabel yang dideklarasikan dengan `let` memiliki scope block dan dapat diubah nilainya.

```javascript
let age = "aldo"
age = "faldo"
console.log(age)
```

## const

`const` juga diperkenalkan di ES6. Variabel yang dideklarasikan dengan `const` memiliki scope block dan nilainya tidak dapat diubah setelah dideklarasikan.

```javascript
const myName = "aldo"
console.log(myName)
```