# Steps
## Making Accordian in restaurantMenu
### Finding Categories & filtering it over ItemCategory.  
```js
  const categories =
    resInfo?.cards[2]?.groupedCard?.cardGroupMap?.REGULAR?.cards.filter(
      (c) =>
        c.card.card?.["@type"] ==
        "type.googleapis.com/swiggy.presentation.food.v2.ItemCategory"
    );
  console.log(categories);

```
### Writing logic in RestaurantMenu.js for mapping categories.

```js
  return (
    <div className="text-center ">
      <h1 className="font-bold my-6 text-2xl">{name}</h1>
      <p className="font-bold text-lg">
        {cuisines.join(", ")} - {costForTwoMessage}
      </p>
      {/* Categories accordian */}
      {categories.map((category) => (
        <RestaurantCategory />
      ))}
    </div>
  );

```

### Creating RestaurantCategory.js

```js
import React from "react";

//building for according section in menu.
const RestaurantCategory = () => {
  return (
    <div>
      {/* Accordian Header */}
      ResCategory
      {/* Accordian body */}
    </div>
  );
};

export default RestaurantCategory;

```
# Notes
## Higher order components
It is normal js function  which takes a component as an input ,enhances it & returns it back as component.

# Notes
### Higher order components
It is a function that takes up the component, enhances it & returns a componnet with enhanced capability.

Note- I havent implemented this feature in our app becuse in the latest swiggy api promoted label is not there.

Restaurant.js
```js
// Higher Order Component

// input - RestaurantCard =>> RestaurantCardPromoted

export const withPromtedLabel = (RestaurantCard) => {
  return (props) => {
    return (
      <div>
        <label className="absolute bg-black text-white m-2 p-2 rounded-lg">
          Promoted
        </label>
        <RestaurantCard {...props} />
      </div>
    );
  };
};
```

Writing logic for promoted restaurant.

```js
   <div className="flex flex-wrap">
        {filteredRestaurant.map((restaurant) => (
          <Link
            key={restaurant.data.id}
            to={"/restaurants/" + restaurant.data.id}
          >
            <RestaurantCard resData={restaurant} />
            {restaurant.data.promoted ? (
              <RestaurantCardPromoted resData={restaurant} />
            ) : (
              <RestaurantCard resData={restaurant} />
            )}
          </Link>
        ))}
      </div>
```
### Why higher order components?

## Data layer

* All the react appplications has 2 layer.Data layer & UI layer.
* UI layer is very static.
* Data layer controls your UI Layer.
* UI Layer - JSX
* Data Layer - state,props,local variables, js inside jsx.

If you know how to manage data layer you will make awesome projects.

