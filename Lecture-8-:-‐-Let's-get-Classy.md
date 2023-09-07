# Steps

Functional component
```js
import React from "react";

const User = () => {
  return (
    <div className="user-card">
      <h2>Name : Hrushikesh</h2>
      <h3> location : Mumbai</h3> <h4>contact @hrushikesh</h4>
    </div>
  );
};

export default User;

```
Class based component
```js
import React from "react";

class UserClass extends React.Component {
  render() {
    return (
      <div className="user-card">
        <h2>Name : Hrushikesh</h2>
        <h3> location : Mumbai</h3> <h4>contact @hrushikesh</h4>
      </div>
    );
  }
}

export default UserClass;

```

### Props

About.js
```js
import User from "./User";
import UserClass from "./UserClass";

const About = () => {
  return (
    <div>
      <h1>About</h1>
      <User name={"Hrushikesh from function"} />
      <UserClass name={"Hrushikesh from class"} />
    </div>
  );
};

export default About;

```
User.js
```js
import React from "react";

const User = ({ name }) => {
  return (
    <div className="user-card">
      <h2>Name : {name}</h2>
      <h3> location : Mumbai</h3> <h4>contact @hrushikesh</h4>
    </div>
  );
};

export default User;

```

Userclass.js
```js
import React from "react";

class UserClass extends React.Component {
  constructor(props) {
    super(props);
    console.log(props);
  }
  render() {
    return (
      <div className="user-card">
        <h2>Name : {this.props.name}</h2>
        <h3> location : Mumbai</h3>
        <h4>contact @hrushikesh</h4>
      </div>
    );
  }
}

export default UserClass;

```

### Destructuring the props

```js
import React from "react";

class UserClass extends React.Component {
  constructor(props) {
    super(props);
    console.log(props);
  }
  render() {
    const { name, location } = this.props;
    return (
      <div className="user-card">
        <h2>Name : {name}</h2>
        <h3> location : {location}</h3>
        <h4>contact @hrushikesh</h4>
      </div>
    );
  }
}

export default UserClass;

```

### State variables in class based components

* In class based components states are big objects & all of the states are defined in this one object.
* In render we have to destructure the state object & then use it component.

```js
import React from "react";

class UserClass extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      count1: 0,
      count2: 1,
    };
  }
  render() {
    const { name, location } = this.props;
    const { count1, count2 } = this.state;
    return (
      <div className="user-card">
        <h1> count1 : {count1}</h1>
        <h1> count2 : {count2}</h1>
        <h2>Name : {name}</h2>
        <h3> location : {location}</h3>
        <h4>contact @hrushikesh</h4>
      </div>
    );
  }
}

export default UserClass;

```

### updating state variable 
```js
import React from "react";

class UserClass extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      count1: 0,
    };
  }
  render() {
    const { name, location } = this.props;
    const { count1 } = this.state;
    return (
      <div className="user-card">
        <h1> count1 : {count1}</h1>
        <button
          onClick={() => {
                // never update the state variables directly.Always use setstate
            this.setState({
              count1: this.state.count1 + 1,
            });
          }}
        >
          count increase{" "}
        </button>
        <h2>Name : {name}</h2>
        <h3> location : {location}</h3>
        <h4>contact @hrushikesh</h4>
      </div>
    );
  }
}

export default UserClass;

```
# Notes