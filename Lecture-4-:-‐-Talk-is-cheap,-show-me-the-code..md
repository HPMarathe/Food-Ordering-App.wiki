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

### Step 2 :- Created Header 

```js
const Header = () => {
  return (
    <div className="header">
      <div className="logo-container">
        <img
          className="logo"
          src="https://marketplace.canva.com/EAFWlQ4Qej8/1/0/1600w/canva-cute-simple-circle-arch-burger-restaurant-food-logo-Uw2gWn06qcA.jpg"
          alt=""
        />
      </div>
      <div className="nav-items">
        <ul>
          <li>Home</li>
          <li>About Us</li>
          <li>Contact us</li>
          <li>Cart</li>
        </ul>
      </div>
    </div>
  );
};
```

### Add styling for header
```css
header {
    display: flex;
    justify-content: space-between;
    border: 1px solid black;
}


.logo{
width: 150px;
}

.nav-items > ul 1{
    padding: 0px 20px;
font-size: 24px;
    display: flex;
    list-style-type:none ;
}

.nav-items>ul>li{
    padding: 10px;
    margin: 10px;
}

```
### Creating Body & putting it in AppLayout

```js
const Body = () => {
  return (
    <div className="body">
      <div className="search">Search</div>
      <div className="res-container">
        {resList.map((restaurant) => (
          <RestaurantCard key={restaurant.info.id} resData={restaurant} />
        ))}
      </div>
    </div>
  );
};
const AppLayout = () => {
  return (
    <div className="app">
      <Header />
      <Body />
    </div>
  );
};
```

### Created separate restaurantcard.
```js
const RestaurantCard = (props) => {
  const { resData } = props;

  const { name, cuisines, costForTwo, avgRating, cloudinaryImageId } =
    resData?.info;
  // console.log(props);
  return (
    <div className="res-card" style={{ backgroundColor: "lightgray" }}>
      <img
        className="res-logo"
        src={
          "https://media-assets.swiggy.com/swiggy/image/upload/fl_lossy,f_auto,q_auto,w_660/" +
          cloudinaryImageId
        }
        alt=""
      />
      <h3>{name}</h3>
      <h4>{cuisines.join(", ")}</h4>
      <h4>{costForTwo}</h4>
      <h4>{avgRating}</h4>
    </div>
  );
};

```

### Creating css for body 
```css
.res-card {
    padding: 5px;
    width:200px;
    height: 400px;
    margin: 5px;

}


.res-card:hover{
    border: 1px solid black;
    cursor: pointer;
}
.search {
    padding: 10px;
}

.res-logo{
    width: 100%;
}

.res-container{
    display: flex;
    flex-wrap: wrap;
  

}

```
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

### Props(Properties)

* They are arguments to a function.
* Whenever you want to render dynamic data you should  use props.
* Props are received as objects.If you do console.log(props) then you will get an object.

```js
const RestaurantCard = (props) => {
  console.log(props);
  return (
    <div className="res-card" style={{ backgroundColor: "lightgray" }}>
      <img
        className="res-logo"
        src="https://media-assets.swiggy.com/swiggy/image/upload/fl_lossy,f_auto,q_auto,w_660/gz0iur8fzk8kr2nbzagq"
        alt=""
      />
      <h3>{props.resName}</h3>
      <h4>{props.cuisine}</h4>
      <h4>4.1 stars</h4>
      <h4>38 minutes</h4>
    </div>
  );
};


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

How to destructure props on the fly?

Here we are basically destructuring the object.
```
const { resName, cuisine } = props
```
```js
const RestaurantCard = ({ resName, cuisine }) => {
  // console.log(props);
  return (
    <div className="res-card" style={{ backgroundColor: "lightgray" }}>
      <img
        className="res-logo"
        src="https://media-assets.swiggy.com/swiggy/image/upload/fl_lossy,f_auto,q_auto,w_660/gz0iur8fzk8kr2nbzagq"
        alt=""
      />
      <h3>{resName}</h3>
      <h4>{cuisine}</h4>
      <h4>4.1 stars</h4>
      <h4>38 minutes</h4>
    </div>
  );
};

```
### optional chaining in js

![](https://media.geeksforgeeks.org/wp-content/uploads/20200615205015/Capture5.PNG)

### Using Array.map() fuction 

* Here we are mapping all of the restaurants from reslist one by one.
* We are giving restaurant in the callback to map.You can use any name in that place.Just  make sure you give same name in mapping dynamic data.In this we are giving value as restaurant for key resData.

```js
      <div className="res-container">
        {resList.map((restaurant) => (
          <RestaurantCard key={restaurant.info.id} resData={restaurant} />
        ))}
      </div>

Suppose we have card-container & we have multiple children as restaurantcards.
React optimises its render cycle if you give keys.

Components of same level should have unique ids because if we tried to add new element in between then oly the added element will render.

If we dont give any keys & here if added any new element, all of the elelments will re-render again.This will affect the performance of the app.

### Index as an key.

https://legacy.reactjs.org/docs/lists-and-keys.html

We can use index as key but it is not recomended as per official documentation.

```js
      <div className="res-container">
        {resList.map((restaurant,index) => (
          <RestaurantCard key={index} resData={restaurant} />
        ))}
      </div>

```

If you dont have unique id then you can use index as key.

Not using Key (not accceptable) <<<< index as key <<<<<<<<< unique id(best practice)