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