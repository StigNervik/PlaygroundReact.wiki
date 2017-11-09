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

## Create the react project
A simple way to get started with React is by installing the Create React App package.
It uses tools like Babel and webpack under the hood, but works with zero configuration.

Webpack allows you to develop JavaScript application in a modular way.
> When webpack processes your application, it recursively builds a dependency graph that includes every module 
> your application needs, then packages all of those modules into a small number of bundles - often only one - to
> be loaded by the browser.

https://webpack.js.org

Babel is a JavaScript compiler. The reason for installing Babel is to be able to use the latest JavaScript syntax right now without waiting for browser support.

https://babeljs.io/

Start by opening a terminal/console.We name the application playground-react, since this is a project for learning react.  

    sudo yarn global add create-react-app
    create-react-app playground-react
    cd playground-react
    yarn start

Then we have that project up and running.  
Add some folders to the src (source) folder to get better project structure.

    mkdir components
    mkdir styles
    mkdir test
    mkdir core
    mkdir images

Open the project in a IDE, I prefer Atom (https://atom.io/), but other IDE like Visual Studio Code will work fine. 
Edit the index.html and change the title to Playground react.
Move the App.js from src to src/components:
    
    mv App.js components

Move the App.css from src to src/styles:

    mv App.css styles

## Model
See Playground repository for an UML description of the model of the application.

Create the core classes for the native model. 

The Unit and UnitFactory will be the core classes.
An Unit can have states like alarm, fault, disablement, ON or OFF. 
An Unit can have relations to other units,
a sort of grouping other units that can be used for activation.
An unit will have properties like name and unique unit id 
(used for identification and look ups in collections).

The UnitFactory class will create, collect, update and delete units.
Create the Unit and UnitFactory class in src/core directory:
   
    
    touch unit.js
    touch unitdirectory.js

## Test
When learning a new programming language or a framework it is wise to use test driven driven development, well it always wise to write unit test. Use unit test to verify functionality and it can also be used to test scaling.
Install the Mocha library (https://mochajs.org/) and the Chai assertion library (http://chaijs.com/) for writing unit tests:

    yarn add --dev jest
    yarn add --dev babel-jest

    yarn add mocha --dev
    yarn add chai --dev

Add a test file for the Unit and UnitFactory class in the src/test directory:

    touch unit.test.js
    touch unitfactory.test.js

Update the test script in package.json file:

    "test": "mocha --compilers ./src/test/*.test.js",
     
    
  
   



     
  
   







