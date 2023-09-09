# Steps

## Creating a custom hook.

###  RestaurantMenu.js

```js
import useRestaurantMenu from "../utils/useRestaurantMenu";

  const RestaurantMenu = () => {
  const { resid } = useParams();
  const resInfo = useRestaurantMenu(resid);
```

###  create useRestaurantMenu

* The contract here is useRestaurantMenu will get resid as input & resInfo  as output.
starting with the logic part
* started with useEffect for fetching menu.
* writtten fetcch logic & returned resInfo.


```js
import React, { useEffect, useState } from "react";
import { MENU_API } from "./constants";

const useRestaurantMenu = (resid) => {
  const [resInfo, setResInfo] = useState(null);

  useEffect(() => {
    fetchMenu();
  }, []);

  const fetchMenu = async () => {
    const data = await fetch(MENU_API + resid);
    const json = await data.json();
    console.log(json);
    setResInfo(json.data);
  };

  return resInfo;
};

export default useRestaurantMenu;

```
### useOnlineStatus

```js
import React, { useEffect, useState } from "react";

const useOnlineStatus = () => {
  const [onlineStatus, setOnlineStatus] = useState(true);
  useEffect(() => {
    window.addEventListener("offline", () => {
      setOnlineStatus(false);
    });
    window.addEventListener("online", () => {
      setOnlineStatus(true);
    });
  }, []);
  return onlineStatus;
};

export default useOnlineStatus;

```
### Using hook in Body.js

```js
 const onlinesttatus = useOnlineStatus();

  if (onlinesttatus === false) return <h1> You are offline</h1>;

  return listOfRestaurants?.length == 0 ? (
    <Shimmer />
  ) : (
```

 
### Using hook in Header.js
```js
import useOnlineStatus from "../utils/useOnlineStatus";

const Header = () => {
  const onlineStatus = useOnlineStatus();

  return (
    <div className="header">    
      <div className="nav-items">
        <ul>
          <li>Online status: {onlineStatus ? "✅" : "🔴"}</li>
          <li>

```
## Lazy loading

### Creating Grocery component

```js
import React from "react";

const Grocery = () => {
  return (
    <>
      <h1>Instamart</h1>
      <h1>Our grocery's online store like Instamart</h1>
    </>
  );
};

export default Grocery;
```

### Importing as lazy component
```js
import React, { Suspense, lazy } from "react";

const Grocery = lazy(() => import("./components/Grocery"));
```

### Use suspense while rendering in element in App.js

```js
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
        path: "/grocery",
        element: (
          <Suspense fallback={<h1>Loading ....</h1>}>
            <Grocery />
          </Suspense>
        ),
      }
    ],
  },
]);
```

### Theory of Lazyloading
 It is also called as Chunking, Code Splitting, Dynamic Bundling, lazy Loading, on demand loading, dynamic imoprt.
#### Why to use?
* Take an example of Makemytrip.It is a big web app which consists of different segments such as hotel , train , bus bookings etc.
* If you keep all of these code in single js file.The file will become very big.This big file will take more time to load & app will become slow.
* For this reson we bundle different js files according to need as if you click on hotel it will only bundle the hote.js code.
* This is the basic functionality of bundler that is to bundle all of  the code in single js file.You can check on browser ==> network ===> js
# Notes

### Single responsibility principle

* Each component should have single responsibility of handing/rendering that component.
* you shouldnt create multiple things in single component.otherwise the same component will have multiple responsibilty.


### Modularity
* We break down our code into small small components/modules.So that our code will be reusable,maintainable,testable.

### Why hooks used?
They are utility function.eg usestate useeffect useparams.

### Why custom hooks?
we will take out some responsibility from component & abstract it inside a hook so that code will be modulor,optimised.

### How to write custom hooks?
Make a contract - What is the input of the hook & what is the output of the hook.

