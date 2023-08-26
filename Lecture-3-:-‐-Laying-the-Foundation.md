# Steps to follow:
### Step 1 :- Create a Script

Create a script to run in dev & production mode in package.json
```json
  "scripts": {
    "start":"parcel index.html",
    "build":"parcel build index.html"
  },
```

Now, you can give these commands to host a live server.

To run in Development Mode
```bash
npm start
```
To run in Production Mode
```bash
npm run build
```

# Notes

### JSX
* We can write react without JSX.
* We are writing JSX just because it is simpler,efficient to write & developer friendly.
* JSX is not htlml inside js it is html like syntax.
* We can write inline css, js & html inside JSX.
* JS Engine does not understand JSX.
* JSX is transpiled by bundler in our case ny parcel & it is rendered on the browser.
* Babel is dependency for parcel.
* Parcel is just a package manager.Babel converts JSX Code into the code which browser understands.
* Babel is compiler/transpiler for JSX/React code.
* JSX => React.createElement => ReactElement(JSX objects) => HTML Element which renders on the browser.
* Always use camelCase in JSX.
* JSX in singleline dont require brackets.
* JSX in multiline require brackets.
```js

const jsheading = (
 <h1>React using JSX</h1>
 <h2>Second comment</h2>
)
```

### React components
There are 2 types:-
1. Class based
2. Function based

### Functional Components
* It is normal js function which returns some JSX or React Elements.
* Always start naming with capital letters.
* These both functions are same.

```js
const Heading1 = () => {
  return <h1> Namaste</h1>
}
```

```js
const Heading2 = () => (
   <h1> Namaste2</h1>
)
```
### Rendering a Element

```js
root.render(heading)
```

### Rendering a Component

```js
root.render(<Heading component/>)
```
### What is Component Composition?
Component inside component.

Here we are giving Title inside Headingcomponent.
```js
import React from "react";
import ReactDOM from "react-dom/client";

const Title = () => (
  <h1 className="head" tabIndex="5">
    Welcome using JSX
  </h1>
);

const HeadingComponent = () => (
  <>
    <div className="container">
      <Title />
      <h1 className="heading">Functional component</h1>
      <div className="container1"></div>
    </div>
  </>
);

const root = ReactDOM.createRoot(document.getElementById("root"));

root.render(<HeadingComponent />);

```
### Using Normal function instead of Arrow function

```js
import React from "react";
import ReactDOM from "react-dom/client";


const Title = function () {
  return (
    <h1 className="head" tabIndex="5">
      Welcome using JSX
    </h1>
  );
};

const HeadingComponent = () => (
  <>
    <div className="container">
      <Title />
      <h1 className="heading">Functional component</h1>
      <div className="container1"></div>
    </div>
  </>
);
```

### Using js inside JSX.
Give curly brackets & write ypur js.
```js
const Title = function () {
  return (
    <h1 className="head" tabIndex="5">
      Welcome using JSX
    </h1>
  );
};

const HeadingComponent = () => (
  <>
    <div className="container">
      {Title()}
      <h1 className="heading">Functional component</h1>
      <div className="container1"></div>
    </div>
  </>
);

const root = ReactDOM.createRoot(document.getElementById("root"));

root.render(<HeadingComponent />);

```


### JSX protects website from cross side scripting attack.

Here data in JSX we injecting as js could be having mallicious files.

So these Js code is sanitized by JSX before executing.
```js
const Heading = () => (
  <h1 className="head" tabIndex="5">
    {data}
  </h1>
);

```

### Ways to write functional component in react.

```js

const Title = () => (
  <h1 className="head" tabIndex="5">
    Welcome using JSX
  </h1>
);


const HeadingComponent = () => (
  <>
    <div className="container">
      //{Title()} or
     //<Title/> or
     //<Title></Title>
      <h1 className="heading">Functional component</h1>
      <div className="container1"></div>
    </div>
  </>
);

```

### How to write react elelment inside functional component

```js
const title = <h1 className="head">react elelment</h1>;

const HeadingComponent = () => (
  <>
    <div className="container">
      {title}
      <h1 className="heading">Functional component</h1>
      <div className="container1"></div>
    </div>
  </>
);

const root = ReactDOM.createRoot(document.getElementById("root"));

root.render(<HeadingComponent />
```

### How to write react element inside react element?

```js
const element = <span>react element 0</span>;
const title = (
  <h1 className="head">
    react elelment
    <br />
    {element}
  </h1>
);
```