# A playground for learing React

The main goal for this project is to learn React by creating a project. Learn by doing.

## Platform
I use the Linux/Ubuntu environment when developing this project, but there is no problem to use macOS or Windows.


## Installation
To start React you have to install package manager npm or Yarn, I prefer Yarn since it is faster than npm.

To install Yarn: https://yarnpkg.com/en/

To install npm: https://www.npmjs.com

To install nodejs: https://nodejs.org/en/
You´ll need to have Node >= 6.11.0 on your machine to run React.

## Setup the react project
A simple way to get started with React is by installing the Creact React App package. In this playgroud project we are going to Yarn, Babel and Webpack to create the React application.

### Create a project
Start by opening a terminal/console.
Create a project directory and run ini to create the package.json file:  

    mkdir playground-react
    cd playground-react
    yarn init
When running the init command you will be asked some questions that will be input to the package file. 
Feel free to type in what you want, you can update the package.json after the installation if you like.

### Install Webpack
Webpack allows you to develop JavaScript application in a modular way.
> When webpack processes your application, it recursively builds a dependency graph that includes every module 
> your application needs, then packages all of those modules into a small number of bundles - often only one - to
> be loaded by the browser.
Check of this link: https://webpack.js.org

    yarn add webpack webpack-dev-server path

After the installation you will see a yarn.lock and yarn.error file and node_modules folder presented in your project folder. 
Create a Webpack configuration file in the project folder:

    touch webpack.config.js

### Install Bable
Bable is a JavaScript compiler. The reason for installing Bable is to be able to use the lates JavaScript syntax right now without waiting for browser support.
 
    yarn add babel-loader babel-core babel-present-es2017 babel-present-react --dev

After installation of those packages, you need to create babel configuration file in your project directory.

    touch .babelrc


## Native Model

## Main views