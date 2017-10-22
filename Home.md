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

### Create main application files
Create the main application files:

    mkdir src
    cd src
    touch app.html app.js

Open the app.html file and type in the following:

    <!DOCTYPE html>
    <html lang="en">
        <head>
            <title>React playground</title>
            <meta charset="utf-8">
            <meta content="author" description="Playground to learn React">
        </head>
        <body>
            <div id="app"></div>
        </body>
    </html>

### Install Webpack
Webpack allows you to develop JavaScript application in a modular way.
> When webpack processes your application, it recursively builds a dependency graph that includes every module 
> your application needs, then packages all of those modules into a small number of bundles - often only one - to
> be loaded by the browser.
Check of this link: https://webpack.js.org

    yarn add webpack webpack-dev-server path

Install the webpack plugin that simplifies the creation of html files to serve your webpack bundels.
    
    yarn add html-webpack-plugin

After the installation you will see a yarn.lock and yarn.error file and node_modules folder presented in your project folder. 
Create a Webpack configuration file in the project folder:

    touch webpack.config.js

Type in the following in webpack.config.js file:

    const path = require('path');

    const HtmlWebpackPlugin = require('html-webpack-plugin');
    const HtmlWebpackPluginConfig = new HtmlWebpackPlugin({
        template: './src/app.html',
        filename: 'app.html',
        inject: 'body'
    })
    module.exports = {
        entry: './src/app.js',
        output: {
            path: './bin',
            filename: 'app.bundle.js'
        },
        module: {
            loaders: [
                { test: /\.js$/, loader: 'babel-loader', exclude: /node_modules/ },
                { test: /\.jsx$/, loader: 'babel-loader', exclude: /node_modules/ }
            ]
        }
    };

    plugins: [HtmlWebpackPluginConfig]
    }
    

### Install Babel
Babel is a JavaScript compiler. The reason for installing Babel is to be able to use the latest JavaScript syntax right now without waiting for browser support.
 
    yarn add babel-loader babel-core babel-preset-es2017 babel-preset-react --dev

After installation of those packages, you need to create babel configuration file in your project directory.

    touch .babelrc

Type in the following in the configuration file:

    {
        "presets":[
            "es2017", "react"
        ]
    }  


Checkout the following link for more information:
https://babeljs.io

### Main react file 

Install the react and react-dom packages in your application.

    yarn add react react-dom

Create the main file for the React application App.jsx
Create the file from the terminal:

    mkdir components
    cd components 
    touch App.js

Open the App.js in an editor and type in the following:

    import React from 'react';
    import { Component } from 'react';

    export class App extends Component {
        render() {
            return (
            <div>
                <h1>Playground {name}</h1>
            </div>
            );
        }
    }

Update the app.js with the following:

    import React from 'react';
    import ReactDOM from 'react-dom';
    import App from './components/App.js';

    ReactDOM.render(
        <App name="React" />,
        document.getElementById('root')
    );


### Start the application
To start the application update the package.json file with start element:

    "scripts": {
        "start": "webpack-dev-server"
    },
 
In the terminal run the following command to start the application:

    yarn start --watch





## Native Model

## Main views