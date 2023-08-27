# Steps

### Create Src folder & put app.js in it.
change path in index.html as build will fail.
```html
  <script type="module" src="./src/App.js"></script>
```

### Create components folder
https://legacy.reactjs.org/docs/faq-structure.html

create Header,body & other folders & divide the code in them.

### Add import & export statement.

```js
export default Header;

```
```js
//1st way
import Header from "./components/Header";

//There are 2 ways to import
//2nd day
import Header from "./components/Header.js";
```
# Notes

### Folder Structure

All of the main code is kept in src folder.

### Js vs jsx extention
no diffference. you can use anything.