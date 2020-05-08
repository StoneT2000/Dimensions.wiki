This page is dedicated to explaining all of the possible configurations for Dimensions

## Dimension Configs

[Link to Documentation](https://stonet2000.github.io/Dimensions/interfaces/_dimension_index_.dimensionconfigs.html)

We pass in configurations as so
```js
const Dimension = require('dimensions-ai');
let myDimension = Dimension.create(dominationDesign, dimensionConfigs);
```

These are the following fields you can put into the dimensionConfigs object

`secureMode: boolean`
This is by default false. When set to true, it runs everything in secure mode by default. This also requires you to setup security appropriately and run as root user. See https://github.com/StoneT2000/Dimensions/wiki/Security for details

## Design Options

## Engine Options

## Match Options