# Steps

### Calling an API
here calling an API For fetching restaurants instead of using hardcoded value(resList)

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


  