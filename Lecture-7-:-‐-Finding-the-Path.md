# Steps

### Installing React-router-dom
```bash
npm i react-router-dom
```
### Import createBrowserRouter

```js 
import { createBrowserRouter } from "react-router-dom";
```

### Implementing createBrowserRouter in App.js

createBrowserRouter decides What will happen on specific path.

createBrowserRouter takes a list/array of Objects/paths. Path is an object.

created appRouter
```js
const appRouter = createBrowserRouter([
  {
    path: "/",
    element: <AppLayout />,
  },
  {
    path: "/about",
    element: <About />,
  },
]);
```

Import RouterProvider
```js 
import { RouterProvider, createBrowserRouter } from "react-router-dom";

root.render(<RouterProvider router={appRouter} />);

```

### React-router-dom also provides a default error page.

searching for http://localhost:1234/55555

```
 Unexpected Application Error!
404 Not Found
💿 Hey developer 👋

You can provide a way better UX than this when your app throws errors by providing your own ErrorBoundary or errorElement prop on your route.
```

### Creating our Error.js component & putting it in appRouter.

* Error.js
```js
import React from "react";

const Error = () => {
  return (
    <div>
      <h1>Oops!!</h1>
      <h2>Something went wrong!!</h2>
    </div>
  );
};

export default Error;

```

* Importing Error component in App.js & putting it in appRouter
```js
import Error from "./components/Error";

const appRouter = createBrowserRouter([
  {
    path: "/",
    element: <AppLayout />,
    errorElement: <Error />,
  },
  {

```

### useRouteError hook 
importing useRouteError from react-router-dom
```js
import React from "react";
import { useRouteError } from "react-router-dom";

const Error = () => {
  const err = useRouteError();
  console.log(err);
  return (
    <div>
      <h1>Oops!!</h1>
      <h2>Something went wrong!!</h2>
    </div>
  );
};

export default Error;

```
```
ErrorResponse {status: 404, statusText: 'Not Found', internal: true, data: 'Error: No route matches URL "/55555"', error: Error: No route matches URL "/55555"
    at getInternalRouterError (http://localhost:1234/index.727…}
data
: 
"Error: No route matches URL \"/55555\""
error
: 
Error: No route matches URL "/55555" at getInternalRouterError (http://localhost:1234/index.7271efb6.js:33374:57) at createRouter (http://localhost:1234/index.7271efb6.js:31229:21) at createBrowserRouter (http://localhost:1234/index.7271efb6.js:28053:37) at 2kQhy.react/jsx-dev-runtime (http://localhost:1234/index.7271efb6.js:2981:59) at newRequire (http://localhost:1234/index.7271efb6.js:71:24) at http://localhost:1234/index.7271efb6.js:122:5 at http://localhost:1234/index.7271efb6.js:145:3
message
: 
"No route matches URL \"/55555\""
stack
: 
"Error: No route matches URL \"/55555\"\n    at getInternalRouterError [[Prototype]]
: 

status
: 
404
statusText
: 
"Not Found"
```

* Using these in error page

```js 
      <h3>
        {err.status} : {err.statusText}
      </h3>

```

### Configuring children components & Outlet

Even now if we are gong on http://localhost:1234/about you can notoce that all of the components such as header, footer are not there.
For this you want to create a children in root(/) path & give outlet in appLayout.

````js

const appRouter = createBrowserRouter([
  {
    path: "/",
    element: <AppLayout />,
    errorElement: <Error />,
    children: [
      {
        path: "/",
        element: <Body />,
      },
      {
        path: "/about",
        element: <About />,
      },
      {
        path: "/contact",
        element: <Contact />,
      },
    ],
  },
]);


```

```js
import { Outlet, RouterProvider, createBrowserRouter } from "react-router-dom";

const AppLayout = () => {
  return (
    <div className="app">
      <Header />
      <Outlet />
    </div>
  );
};

```

### Navigating to new/other pages without reload the page.

* this anchor tag refreshes the page.
```js
          <li>
            <a href="/about">About Us</a>
          </li>

```

* React dom provides link so that the page will not reload it will only refresh the component.
* Everything in react is just components & it never reload the page that is why react is single page application.
```js
        <ul>
          <li>
            <Link to="/"> Home</Link>
          </li>
          <li>
            <Link to="/about">About Us</Link>
          </li>
          <li>
            <Link to="/contact">Contact Us</Link>
          </li>

```
# Notes

### useeeffect

### useState

* useState is meant to be called inside functional component.
```console
index.js:1 Warning: Invalid hook call. Hooks can only be called inside of the body of a function component. This could happen for one of the following reasons:
1. You might have mismatching versions of React and the renderer (such as React DOM)
2. You might be breaking the Rules of Hooks
3. You might have more than one copy of React in the same app
```

* useState is used for creating local state variable inside functional components.
* try to create usestate on the top of the functional component.because js is sychronus language.
* Never create usesstate in if else loop/any other loop/function.This will create inconsistencies.
```js

if (){
  const [listOfRestaurants, setListOfRestaurants] = useState([]);
}
```

* useState is meant for higher level.Always create it on top.

### 2 Types of routing
1. Server side routing  - if click on anchor tag it makes network call & it reloads the page & take data from server. 
2. Client side routing - does not make network call. It fetches all of the code once & in between it is just changing he component.