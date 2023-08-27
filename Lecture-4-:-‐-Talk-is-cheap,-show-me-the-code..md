# Steps to follow

### Step1 :- Decided to make food ordering App & plan the pages/components to use.

   * Header
 *  - Logo
 *  - Nav Items
 * Body
 *  - Search
 *  - RestaurantContainer
 *    - RestaurantCard
       - Img
       - Name of Res, Star Rating, cuisine, delery tie
 * Footer
 *  - Copyright
 *  - Links
 *  - Address
 *  - Contact

# Notes

### Different ways to give style in JSX

* Making style.css file 

* In-line css

So here first curly brace is for writing js inside JSX & 2nd curly brace is for js object.
```jsx 
const RestaurantCard = () => {
  return (
    <div className="res-card" style={{ backgroundColor: "gray" }}>
      <h3>Kavitas Kitchen</h3>
    </div>
  );
};
```

### Props

It is properties.
They are arguments to a function.
Props are received as objects.

```js
const RestaurantCard = (props) => {
  console.log(props);
  return (
  )
}

const Body = () => {
  return (
    <div className="body">
      <div className="search">Search</div>
      <div className="res-container">
        <RestaurantCard resName="Persian Darbar" cuisine="North Indian" />
        <RestaurantCard resName="KFC" cuisine="burger, Fast Food" />
      </div>
    </div>
  );
};

```

```js
![]("C:\Users\marat\OneDrive\Pictures\console.log(props).png")
```