# Steps

### Importing & Adding useEffect in Body.js 

* Import useEffect as named import.
* Putting console.log in useEffect & in body to check which is printed first.
* First output will be "body render" as first all of the body component will render & then "useeffect called" because useEffect is called after the render cycle for body component is completed. 
 

```js
import { useEffect, useState } from "react";
import resList from "../utils/mockdata";
import RestaurantCard from "./RestaurantCard";

const Body = () => {
  const [listOfRestaurants, setListOfRestaurants] = useState(resList);

  useEffect(() => {
    console.log("useeffect called.");
  }, []);

  console.log("body render");
  return (
    <div className="body">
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
      <div className="res-container">
        {/* map over listOfRestaurants variable because it is getting tracked by react & will update the value after rerendering */}
        {listOfRestaurants.map((restaurant) => (
          <RestaurantCard key={restaurant.info.id} resData={restaurant} />
        ))}
      </div>
    </div>
  );
};

export default Body;

```

On the console you will get output like this
```console 
body render
useeffect called
```
### Logic for fetching data
```js
useEffect(() => {
    fetchData();
  }, []);

  //creating a function which will fetch data from API.
  //fetch is an API provided by browser which give apromise.Because of this we have to use async await.we can also use .then.
  const fetchData = async () => {
    const data = await fetch(
      "https://www.swiggy.com/dapi/restaurants/list/v5?lat=19.1370256&lng=72.8549697&is-seo-homepage-enabled=true&page_type=DESKTOP_WEB_LISTING"
    );

    const json = await data.json();
    console.log(json);
    // loads  --> Rendering  --> calling API(after 500 ms will get response) --> Rerender the result from live API.
    //setListOfRestaurant is responsible for Rerender the result from live API.
    setListOfRestaurants(
      json?.data?.cards[2]?.card?.card?.gridElements?.infoWithStyle?.restaurants
    );
  };
```

### creating search functionality
* Because we are putting value="" we cannot change the input value.

```js
        <div className="search">
          <input
            type="text"
            className="search-box"
            value=""
            }}
          />
          <button> Search </button>
```

* Implementing state variable.

created searchText state variable & putting value={searchText}.

Also implemented onchange to setSearchText so that we can dynamically change value.

```js
const Body = () => {

  const [searchText, setSearchText] = useState("");

return listOfRestaurants?.length == 0 ? (
    <Shimmer />
  ) : (
    <div className="body">
      <div className="filter">
        <div className="search">
          <input
            type="text"
            className="search-box"
            value={searchText}
            onChange={(e) => {
              setSearchText(e.target.value);
            }}
          />
```

* Implemented button logic 

```js
          <button
            onClick={() => {
              //writing logic for filteredRestaurant - always filtering from all restaurants
              //using .inclues so if you search for one word it will give results for that word.
              const filteredRestaurant = listOfRestaurants.filter((res) =>
                res?.info?.name.toLowerCase().includes(searchText.toLowerCase())
              );
              setListOfRestaurants(filteredRestaurant);
            }}
          >
            Search
          </button>
```
* creating a separate state variable for filtering restaurant
```js
const Body = () => {
  const [filteredRestaurants, setFilteredRestaurants] = useState([]);
```

* setting state variable for filtering restaurant - setFilteredRestaurants
```js
  const fetchData = async () => {
    const data = await fetch(
      "https://www.swiggy.com/dapi/restaurants/list/v5?lat=19.1370256&lng=72.8549697&is-seo-homepage-enabled=true&page_type=DESKTOP_WEB_LISTING"
    );

    const json = await data.json();
    console.log(json);
    // loads  --> Rendering  --> calling API(after 500 ms will get response) --> Rerender the result from live API.
    //setListOfRestaurant is responsible for Rerender the result from live API.
    setListOfRestaurants(
      json?.data?.cards[2]?.card?.card?.gridElements?.infoWithStyle?.restaurants
    );
    setFilteredRestaurants(
      json?.data?.cards[2]?.card?.card?.gridElements?.infoWithStyle?.restaurants
    );
  };

```

*Mapping out on filteredRestaurants instead of listOfRestaurants

listOfRestaurants - using this variable to store all of the restaurants.so that we can filter out any results we want.

filteredRestaurants - using this variable to render all of the filtered restaurants.

```js
          <div className="res-container">
        {/* map over filteredRestaurants variable as first time in the variable both filteredRestaurants & listOfRestaurants are same but if we filtered it for any result then it should render the filtered results*/}
        {filteredRestaurants?.map((restaurant) => (
          <RestaurantCard key={restaurant.info.id} resData={restaurant} />
        ))}
      </div>
```

* Improving button logic

setFilteredRestaurants instead of setListOfRestaurants

```js
          <button
            onClick={() => {
              //writing logic for filteredRestaurant - always filtering from all restaurants
              //using .inclues so if you search for one word it will give results for that word.
              const filteredRestaurant = listOfRestaurants.filter((res) =>
                res?.info?.name.toLowerCase().includes(searchText.toLowerCase())
              );
              setFilteredRestaurants(filteredRestaurant);
            }}
          >
            Search
          </button>
```

### Changing the filter logic 

setFilteredRestaurants instead of setListOfRestaurants
```js
        <button
          className="filter-btn"
          onClick={() => {
            const filteredList = listOfRestaurants.filter(
              (res) => res.info.avgRating > 4.2
            );
            setFilteredRestaurants(filteredList);
          }}
        >
          Top rated restaurant
        </button>{" "}
      </div>
```
# Notes

### Monolith vs Microservice Architecture

**Monolith**

* In monolith we have all of this services together in a single project. - API, SMS sending, UI, Authentication, connnection of DB ,etc.
* If we want to do a single change we have to build & deploy all of the application again & again after a single change.
* In this you will have to use one tech stack.



**Microservice**
* In microservice we have all of this services together in a single project but it is build as the separate entity. - API, SMS sending, UI, Authentication, connnection of DB ,etc.
* So all of this projects are deployed on different ports.
* So if we want to change code we can change & build it on as the separate entity.
* In this we have separate projects, for each of the service.This is known as separation of concern.
* It follows a single responsibility principle.This means all of the teams are working on their independent service.Every service will have their own  deployement cycle.
* In this you can use multiple tech stack.

### How will these sevices deployed & then interact with each other in microservice?
On different ports you can deploy different services.All of this services will be mapped to same url.For interaction they will call a different api/port.

## Intro to useEffect
If you want to do something after render cycle you should put it in usEffect.

### Syntax of useEffect

* useEffect takes a callback function & dependency array.
* This callback function is called when the render cycle for that component is completed.
* Dependency Array
```js
  useEffect(() => {
    console.log("useeffect called.");
  }, []);

```

### Calling an API
here calling an API For fetching restaurants instead of using hardcoded value(resList)
* There are 2 ways to call an API.
  1. loads  --> API(after 500 ms will get response) --> Render the result
  2. loads  --> Rendering the default layout --> API(after 500 ms will get response) --> Rerender the result
* We will prefer the 2nd way to call an api as it will give good user experience.
* Rerendering in the 2nd way is not much of an issue as in react rendering is effficient & fast.That is what react is known for.

### CORS Extension

### Shimmer UI 
* shimmmering is done for a good user experience.
* It is a skeleton for a website. 
*  loads  --> Rendering the shimmer UI --> API(after 500 ms will get response) --> Rerender the result

### What is conditional Rendering.
Rendering base on conditions
```js

if (listOfRestaurants?.length == 0) {
    return <Shimmer />;
  }

  return (
    <div className="body">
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
      <div className="res-container">
        {/* map over listOfRestaurants variable because it is getting tracked by react & will update the value after rerendering */}
        {listOfRestaurants.map((restaurant) => (
          <RestaurantCard key={restaurant.info.id} resData={restaurant} />
        ))}
      </div>
    </div>
  );
};

```

with using ternary operator.

```js
 //Using ternary operator
  return listOfRestaurants?.length == 0 ? (
    <Shimmer />
  ) : (
    <div className="body">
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
      <div className="res-container">
        {/* map over listOfRestaurants variable because it is getting tracked by react & will update the value after rerendering */}
        {listOfRestaurants.map((restaurant) => (
          <RestaurantCard key={restaurant.info.id} resData={restaurant} />
        ))}
      </div>
    </div>
  );
};
```

### How much times the body will render when you are typing something in search input?

It will render after every single word you typed or removed from input.
```js

const Body = () => {
  
  // Whenever state variables update, react triggers a reconciliation cycle(re-renders the component
  console.log(" Body rendered");
  //Using ternary operator
  return listOfRestaurants?.length == 0 ? (
    <Shimmer />
  ) : (
    <div className="body">
      <div className="filter">
        <div className="search">
          //here i am giving input for checking how much time body is getting rendered.
          <input
            type="text"
            className="search-box"
            value={searchText}
            onChange={(e) => {
              setSearchText(e.target.value);
            }}
          />
          <button
            onClick={() => {
              //writing logic for filteredRestaurant - always filtering from all restaurants
              //using .inclues so if you search for one word it will give results for that word.
              const filteredRestaurant = listOfRestaurants.filter((res) =>
                res?.info?.name.toLowerCase().includes(searchText.toLowerCase())
              );
              setFilteredRestaurants(filteredRestaurant);
            }}
          >
            Search
          </button>
        </div>
```