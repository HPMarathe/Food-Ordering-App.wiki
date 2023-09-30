# Steps

* RestaurantMenu has all the restaurant details & restaurantCategory.
* restaurantCategory will have all the categories fetched from api & logic written for accordian which includes Itemlist.
* Itemlist will have the itemimgage description & other info.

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

```js
import React, { useState } from "react";
import ItemList from "./ItemList";

//building for according section in menu.
const RestaurantCategory = ({ data }) => {
  const [showItems, setShowItems] = useState(false);

  const handleClick = () => {
    setShowItems(!showItems);
  };
  return (
    <div>
      {/* Accordian Header */}
      <div className="w-6/12 m-auto my-4 bg-gray-50 shadow-lg p-4 ">
        <div
          className="flex justify-between cursor-pointer"
          onClick={handleClick}
        >
          <span className="font-bold text-lg">
            {data.title} - ({data.itemCards.length})
          </span>
          <span>🔽</span>
        </div>
        {/* Accordian Body  */}
        {showItems && <ItemList items={data.itemCards} />}
      </div>
    </div>
  );
};

export default RestaurantCategory;

```

### Creating Itemlist.js

```js
import React from "react";
import { CDN_URL } from "../utils/constants";

const ItemList = ({ items }) => {
  //   console.log(items);
  return (
    <div>
      {items.map((item) => (
        <div
          key={item.card.info.id}
          className="p-2 m-2 border-gray-200 border-b-2 text-left flex justify-between"
        >
          <div className="w-9/12">
            <div className="py-2">
              <span>{item.card.info.name}</span>
              <span>
                {" "}
                - ₹
                {item.card.info.price
                  ? item.card.info.price / 100
                  : item.card.info.defaultPrice / 100}
              </span>
            </div>
            <p className="text-xs">{item.card.info.description}</p>
          </div>
          <div className="w-3/12 p-4">
            <div className="absolute">
              <button className="mx-12 p-1 bg-red-700 text-white shadow-lg rounded-lg">
                Add+
              </button>
            </div>
            <img
              src={CDN_URL + item?.card?.info?.imageId}
              alt=""
              className="w-full"
            />
          </div>
        </div>
      ))}
    </div>
  );
};

export default ItemList;

```


# Notes
## Higher order components
It is normal js function  which takes a component as an input ,enhances it & returns it back as component.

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

