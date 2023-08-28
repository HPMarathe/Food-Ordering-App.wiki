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
//2nd way
import Header from "./components/Header.js";
```
### Never hardcode the data in your component file.

make utils folder & create constants.js file
# Notes

### Folder Structure

All of the main code is kept in src folder.

### Js vs jsx extention
no diffference. you can use anything.

### Types of export & import

1. Default export

* In one file you can give only 1 default export.
```js
export default Component;

import Component from "path";
```
2. Named export

* This is used when we are exporting multiple components from the file.

```js

export const Component;

import {Component} from "path";
```