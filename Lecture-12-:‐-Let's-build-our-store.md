# Steps
 Redux Toolkit
  - Install @reduxjs/toolkit and react-redux
  - Build our store
  - Connect our store to our app
  - Slice (cartSlice)
  - dispatch(action)
  - Selector


## Steps 1 - Installing redux-toolkit & react-redux
```bash
npm install @reduxjs/toolkit
npm install react-redux
```

## Steps 2 - Building our store.
### Step 2.1 - Creating appStore.js
Imported configurestore from redux-toolkit.
```js
import { configureStore } from "@reduxjs/toolkit";

const appStore = configureStore({});

export default appStore;

```

### Step 2.2 - Giving Provider in App.js
```js
import { Provider } from "react-redux";

const AppLayout = () => {
  return (
    <Provider store={appStore}>
      <div className="app">
        <Header />
        <Outlet />
      </div>
    </Provider>
  );
};

```

### Step 2.3 - Creating cartSlice
keeeping it in utils
cartSlice.js
```js
import { createSlice } from "@reduxjs/toolkit";

//createslice will take a config.This config will have a name,initialstate,reducers .Initialstate is an object.It will have an items which will be intially empty.Reducers is object.It will take different types of actions.eg additem,clearcart.Each action will have a reducer function.

const cartSlice = createSlice({
  name: "cart",
  initialState: {
    items: [],
  },
  reducers: {
    addItem: (state, action) => {
      state.items.push(action.payload);
    },
    removeItem: (state) => {
      state.items.pop();
    },
    clearCart: (state) => {
      state.items.length = 0;
      //state = [] . This will not work.
    },
  },
});
//export actions & reducer.
export const { addItem, removeItem, clearCart } = cartSlice.actions;

export default cartSlice.reducer;

```

### Step 2.4 - Adding cartSlice to store


appStore.js
```js
import { configureStore } from "@reduxjs/toolkit";
import cartReducer from "./cartSlice";

const appStore = configureStore({
  reducer: {
    cart: cartReducer,
  },
});

export default appStore;

```


### Step 2.5 - Subscribing to store
Selector gives access to whole store but we are just subscribing to cartitems.


Header.js
```js

  //subscribing to store using useselector.
  const cartItems = useSelector((store) => store.cart.items);
  console.log(cartItems);

  return (
    <div className="flex justify-between bg-red-500 shadow-lg">
      <div className="logo-container">
        <img className="h-28 p-2" src={LOGO_URL} alt="" />
      </div>
      <div className=" py-11">
        <ul className="flex">
          <li className="px-2 text-white hover:text-black hover:bg-white rounded-2xl">
            Cart - ({cartItems.length} items)
          </li>

```

### Step 2.6 - Written logic for Additem & dispatched an action

```js
import { useDispatch } from "react-redux";

const ItemList = ({ items }) => {
  const dispatch = useDispatch();
  const handleAddItem = (item) => {
    dispatch(addItem(item));
  };
  return (
    <div>
      {items.map((item) => (
        <div
          key={item.card.info.id}
          className="p-2 m-2 border-gray-200 border-b-2 text-left flex justify-between"
        >
          <div className="w-3/12 p-4">
            <div className="absolute">
              <button
                className="mx-12 p-1 bg-red-700 text-white shadow-lg rounded-lg"
                // onClick={handleAddItem}
                onClick={() => handleAddItem(item)}
              >
                Add+
              </button>
            </div>
           
          </div>
        </div>
      ))}
    </div>
  );
};

export default ItemList;

```
### Step 2.7 - Created Cart page

Cart.js
```js
import { useDispatch, useSelector } from "react-redux";
import ItemList from "./ItemList";
import { clearCart } from "../utils/cartSlice";

const Cart = () => {
  const cartItems = useSelector((store) => store.cart.items);

  const dispatch = useDispatch();

  const handleClearCart = () => {
    dispatch(clearCart());
  };
  return (
    <div className="text-center m-4 p-4">
      <div className="flex justify-around ">
        {" "}
        <h1 className="text-2xl font-bold py-2">Cart</h1>
        <button
          className="text-white bg-red-600 rounded-lg p-2 m-2"
          onClick={handleClearCart}
        >
          Clear cart
        </button>
      </div>
      <div className="w-7/12 m-auto border border-gray-400">
        {cartItems.length === 0 && (
          <h1>Cart is empty.Add items to the cart.</h1>
        )}
        <ItemList items={cartItems} />
      </div>
    </div>
  );
};

export default Cart;

```

# Notes

### Redux

What is a redux-store?
Redux-store is a very big js object & it i.s kept in a central place.
Any component can access this store.It can read, write on this store.

Is it good to keep all the data in very big object?
Yes.For this issue we have slices in the redux-store.It is a small portion of redux-store.

Why do we need slices?
To keep data separate we make logical partitions & make different slices as per the this partitions.

eg for cart - cartslice , for userinfo - userslice

### How to read & write on redux-store.
Write -When you click on the add button it dispatches an action which calls the function which modifies/updates the slice of the store.
Read - Header component is subscribed to the store using a selector.Because of this the cart will be automagicallly update on the UI.

## Interview Questions

Whenever you are using store make sure you are subscribing to right part of the store.

This will be cause of major performance issue if not followed correctly.
```js
  const cartItems = useSelector((store) => store.cart.items);
```
Inefficent way
```js
  const store = useSelector((store) => store);

  const cartItems = store.cart.items;

```