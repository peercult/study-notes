# JavaScript Quick Reference

## DOM
```js
document.getElementById("id");
document.querySelector(".class");
element.textContent = "Hello";
element.classList.add("active");
document.createElement("li");
parent.appendChild(child);
```

## Events
```js
button.addEventListener("click", () => { /* code */ });
// common events: click, input, submit, keydown, mouseover
```

## ES6
- `let` / `const` instead of `var`
- Arrow functions: `(a, b) => a + b`
- Template literals: `` `Hello ${name}` ``
- Destructuring: `const { a, b } = obj;`
- Spread: `[...arr1, ...arr2]`

## JSON
```js
JSON.parse(text);       // string -> object
JSON.stringify(obj);    // object -> string
```

## AJAX / Fetch
```js
fetch("https://api.example.com/data")
  .then((res) => res.json())
  .then((data) => console.log(data))
  .catch((err) => console.error(err));
```

## Libraries vs Frameworks
- **Library** (jQuery, React): you call it when you need it.
- **Framework** (Angular, Vue): it provides the structure and calls your code.
