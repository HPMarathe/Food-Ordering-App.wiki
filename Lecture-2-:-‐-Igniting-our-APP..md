Welcome to the Food-Ordering-App wiki!

# Steps for the React setup with Parcel.

### Step 1 - Initialize NPM

NPM will manage the package
```bash 
npm init
```
Once you initialized npm you will get one more file called _package.json_.
This _package.json_ will track record of all the versions of packages.


### Step 2 - Install Parcel.js 

Once you installed this package _package-lock.json_ will be automatically added in files.

-D :- dev dependency 
```bash 
npm i -D parcel
```

### Step 3 - start localserver
npx is used for executing a package
```bash
npx parcel index.html
``` 

optional - production build
```bash
npx parcel build index.html
``` 
### Step 4 - Install react

```bash
npm i react
``` 

### Step 5 - Install react-dom

```bash
npm i react-dom
``` 

### Step 6 - create .gitignore file & put these files inside it.

```bash
/node_modules
/dist
/.parcel-cache
``` 
### Step 7 - import react & react-dom in App.js

```bash
import React from "react";
import ReactDOM from "react-dom/client";
``` 
### Step 8 - Add type attribute in index.html

```bash
  <script type="module" src="./App.js"></script>
``` 

### Step 9 - Install & add browserlist in package.json

```bash
npm i browserslist
``` 
```bash
  "browserslist": [
    "last 10 versions"
``` 
# Notes for Lecture

Example :-
`"devDependencies": {
    "parcel": "^2.9.3"
  }`

https://www.geeksforgeeks.org/difference-between-tilde-and-caret-in-package-json/

Basically ^ will install minor versions in future & ~ will install major versions

## Diffference betweeen the package.json & package-lock.json

* package.json - will maintain approx versions 

* package-lock.json - will maintain exact versions 


## It is working on my local but it is not working on production.

In package-lock.json there is a section as "integrity".

This integrity maintains a hash value to verify that whatever is running on local is getting deployed on production.

## Node modules

* It is storing all the code for the packages & transitive dependencies of packages that you are installing. 
* Always put it in gitignore file as it can be reinstalled with the help of package-lock.json.
* How many node-modules are there in project? - multiple


command for reinstall
```bash 
npm install
```

## Transitive Dependencies

* Parcel is dependency for our project. But for parcel there are other dependencies like babel.These dependencies can be checked in package-lock.json file in the section of depencies section.

* All of this get installed in node-modules.

* There are multiple package.json.For eg in node modules search for parcel & in src folder you will get package.json which contains dependencies for parcel.This is called Transitive Dependencies.

## Parcel 

* Dev Build
* Local Server
* HMR = Hot Module Replacement
* File Watching Algorithm - written in C++
* Caching - Faster Builds
* Image Optimization
* Minification
* Bundling
* Compress
* Consistent Hashing
* Code Splitting
* Differential Bundling - support older browsers
* Diagnostic
* Error Handling
* HTTPs
* Tree Shaking - remove unused code
* Different dev and prod bundles

## Parcel-cache & dist 

* These files get created when you give npx parcel index.html command.

* dist - optimised code by parcel

## Browserlist
https://browserslist.dev/
* Extremely important feature which will make sure that app will be runnig for that browserlist.
* It may work or not work for other browser versions but surely work which is in list.