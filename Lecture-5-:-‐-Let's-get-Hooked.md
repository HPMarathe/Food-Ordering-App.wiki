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

* make utils folder 
* create constants.js & give named export for logo & cdn url.
```js
export const LOGO_URL =
  "https://marketplace.canva.com/EAFWlQ4Qej8/1/0/1600w/canva-cute-simple-circle-arch-burger-restaurant-food-logo-Uw2gWn06qcA.jpg";

export const CDN_URL =
  "https://media-assets.swiggy.com/swiggy/image/upload/fl_lossy,f_auto,q_auto,w_660/";

```
* create mockData.js file & paste all of resList data & export it.
* create RestaurantCard.js & paste the card logic in it & export it.

### Implementing usestate in Body.js

* Import useState as named import & also import resList as default import.

```js
import { useState } from "react";
import resList from "../utils/mockdata";
```

* Create state variable in react & give default value as resList.

```js
  const [listOfRestaurants, setListOfRestaurants] = useState(resList);
```

* Create filtering logic & use set hook to re-render the value.
```js
      <div className="filter">
        <button
          className="filter-btn"
          onClick={() => {
            const filteredList = listOfRestaurants.filter(
              (res) => res.info.avgRating > 4.2
            );
            setListOfRestaurants(filteredList);
          }}
        >
          Top rated restaurant
        </button>{" "}
      </div>

```
### Map over the listOfRestaurants for updated value.
```js
      <div className="res-container">
        {/* map over listOfRestaurants variable because it is getting tracked by react & will update the value after rerendering */}
        {listOfRestaurants.map((restaurant) => (
          <RestaurantCard key={restaurant.info.id} resData={restaurant} />
        ))}
      </div>

```
 
# Notes

### Folder Structure

All of the main code is kept in src folder.

### Js vs jsx extention
no diffference. you can use anything.

### Types of export & import

1. Default export

* In one file you can give only 1 default export.
* If you give multiple default import you will get following error.
`A module cannot have multiple default exports.ts(2528)
mockdata.js(839, 15): Another export default is here.`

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


### Why react is fast?

Because it is faster in dom manipulation.

## Intro to React Hooks
* Hooks are the normal js utility functions.
* React makes this dom operation/manipulation superfast & efficient.Thats why this large applications of react are superfast.

### usestate Hook

https://react.dev/reference/react/useState
* usestate is a local state variable.
* It maintains state of the function.

* **Whenever a state variable changes react will rerender the component**


import usestate as Named Import
````js
import { useState } from 'react';

````


## How react work Behind the scenes.

### Reconsilliation Algorithm (React Fiber)

