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


### render order

```console
 parent constructor
 parent render
 first Child Constructor
 first Child render
 subChild Constructor
 subChild render
 second Child Constructor
 second Child render
 subChild Constructor
 subChild render
 subChild componentdidmount
 first Child componentdidmount
 subChild componentdidmount
 second Child componentdidmount
 parent component did mount
```

About.js
```js
import React from "react";
import UserClass from "./UserClass";

class About extends React.Component {
  constructor(props) {
    super(props);
    console.log("parent constructor");
  }

  componentDidMount() {
    console.log("parent component did mount");
  }
  render() {
    console.log("parent render");
    return (
      <div>
        <h1>About class</h1>
        <UserClass name={"first "} location={"mumbai"} />
        <UserClass name={"second "} location={"mumbai"} />
      </div>
    );
  }
}

export default About;

```

Userclass.js
```js
import React from "react";
import Todo from "./Todo";

class UserClass extends React.Component {
  constructor(props) {
    super(props);
    console.log(this.props.name + "Child Constructor");
  }

  componentDidMount() {
    console.log(this.props.name + "Child componentdidmount");
  }
  render() {
    console.log(this.props.name + "Child render");

    const { name, location } = this.props;
    return (
      <div className="user-card">
        <h2>Name : {name}</h2>
        <h3> location : {location}</h3>
        <h4>contact @hrushikesh</h4>
        <Todo />
      </div>
    );
  }
}

export default UserClass;

```

Todo.js
```js
import React from "react";

class Todo extends React.Component {
  constructor(props) {
    super(props);
    console.log("subChild Constructor");
  }

  componentDidMount() {
    console.log("subChild componentdidmount");
  }
  render() {
    console.log("subChild render");

    return <h1>ok</h1>;
  }
}

export default Todo;
```

### How to fetch api in class based component?
```js
import React from "react";

class UserClass extends React.Component {
  constructor(props) {
    super(props);
    // console.log(this.props.name + "Child Constructor");
    this.state = {
      userInfo: {
        name: "Dummy",
        location: "Default",
      },
    };
  }

  async componentDidMount() {
    // console.log(this.props.name + "Child componentdidmount");
    const data = await fetch("https://api.github.com/users/HPMarathe");
    const json = await data.json();
    console.log(json);
    this.setState({
      userInfo: json,
    });
  }

  render() {
    // console.log(this.props.name + "Child render");

    const { login, avatar_url } = this.state.userInfo;
    return (
      <div className="user-card">
        <img src={avatar_url} />
        <h2>Login : {login}</h2>
        <h4>contact @hrushikesh</h4>
      </div>
    );
  }
}

export default UserClass;

```

###   componentDidUpdate 

###   componentWillUnmount

### useeffect

# Notes


### React Lifecycle methods

https://projects.wojtekmaj.pl/react-lifecycle-methods-diagram/