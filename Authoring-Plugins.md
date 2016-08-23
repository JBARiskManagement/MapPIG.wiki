# Plugins
The behaviour of MapThing can be extended and modified by implementing plugins. Plugins are written as NodeJS packages.
MapThing provides a javascript API for creating GUI elements and interacting with the map object.

# Package.json
A `package.json` file is require for MapThing to load the plugin. This is a standard NPM `package.json` file which should declare a `main`, `name` and `description` field as described [here](https://docs.npmjs.com/files/package.json).

# Plugin `exports`

The `main` module of the package should export a single function, `setup` which will activate the plugin. This function is responsible for adding the plugins' GUI elements to the MapThing UI and declaring callbacks and any other relationships.
The `setup` function should accept a single argument which is the `state` of the activation toggle switch for the plugin. This is either `on` or `off` 

## Plugin template

main.js:

    module.exports.setup = function(){
        console.log("Doing the plugin setup...");
    };

package.json:

`   {`
       `"name": "MyPlugin",`
       `"version": 1.0.0`
       `"description": "Plugin which does some stuff",`
       `"main": "main.js"`
   `}`

    

