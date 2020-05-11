This page is dedicated to explaining some the important configurations for Dimensions

## Dimension Configs

[Link to Documentation](https://stonet2000.github.io/Dimensions/interfaces/_dimension_index_.dimensionconfigs.html)

We pass in configurations as so
```js
const Dimension = require('dimensions-ai');
let myDimension = Dimension.create(dominationDesign, dimensionConfigs);
```

These are the following fields you can put into the `dimensionConfigs` object

`secureMode: boolean`
This is by default false. When set to true, it runs everything in secure mode by default. This also requires you to setup security appropriately and run as root user. See https://github.com/StoneT2000/Dimensions/wiki/Security for details

## Design Options
[Link to Documentation](https://stonet2000.github.io/Dimensions/interfaces/_design_index_.designoptions.html)

The design options are typically used to configure the match engine and to set the default engine options for all matches.

We pass in configurations as so
```js
const MyDesign = require('./MyDesign');
const myDesign = new MyDesign('name-of-design', designOptions)
```

These are the following fields you can put into the `designOptions` object
`engineOptions` and `override`. See the [Engine Options](#engine-options) section for details on the engine. See below for info on the `override` field. Note that typically you should not be passing in the override field to a design built with Dimensions, it's used for custom designs only.

### Override Options

[Link to Documentation](https://stonet2000.github.io/Dimensions/interfaces/_design_index_.customdesign.overrideoptions.html)

The override options are for configuring a custom design and you pass override options as so

```js
const MyDesign = Dimension.Design.createCustom('name-of-design', overrideOptions);
```

These are the following fields for the `overrideOptions` object

`active`: This is default true when using `createCustom` and otherwise false. Indicates whether we are running custom designs or not

`command`: This is the command to run that will run a match and send to the standard out any updates and match conclusion data. This is always executed in the same directory the dimension is created in.

`arguments`: This is an array of strings that will always get passed into the command provided. There are a few special strings documented [here](https://stonet2000.github.io/Dimensions/enums/_matchengine_index_.matchengine.dynamicdatastrings.html) that will get replaced with dynamic data such as the ID of the agents in a match, the match ID, player names etc.

`resultHandler`: This is a function that will take an array of result strings outputted by the `command` run with the above `arguments` as input. All output after the command run outputs `D_MATCH_FINISHED` are considered result strings and stored into the array that will then be sent to the `resultHandler`. This function is the replacement for the `getResults` function used typically in a Dimensions design, and whatever results the function returns will be the results resolved from running a match and the results passed into the tournament resultHandler.

## Engine Options

[Link to Documentation](https://stonet2000.github.io/Dimensions/interfaces/_matchengine_index_.matchengine.engineoptions.html)

The engine options dictate how the engine handles communication between agents and handle the agent processes. They are typically passed to the design constructor as discussed in the [design options section](#design-options) but can also be passed in at the match and tournament level to override options set at the design level.

## Match Options

