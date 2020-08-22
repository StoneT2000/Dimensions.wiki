You aren't bound to building your AI competition with Javascript/Typescript and using the Dimensions framework, although this is highly suggested. You can code your own custom design or take some existing competition and still get access to key features of Dimensions including tournament running, scaling features (e.g. setting up a backing database and storage) and more.

Here's how to get started

We assume that you have a set of code you can execute to run a **single** match to determine a winner or the rankings of the participating bots. There are 2 requirements for the custom design,
1. The code for the custom design should be able to be run with commands that take the paths to the bot directory/file to execute a match correctly
2. Once the match is over, the commands that ran the match must exit and either print out results or store results somewhere that is accessible

### Step 1

Let's assume that this code can be called by a command called `run_match` and takes in paths to the bot directory/file as arguments, along with anything else you might want such as configuration data.

Then a command being run such as 

```bash
run_match path/to/bot0 path/to/bot1 path/to/bot2 path/to/bot3 ...
```

Suppose this command prints out the relative rankings of the bots in the match, let's say it prints out `[0, 2, 3, 1]` to say bot0 got first, bot2 got second, bot 3 got third, and bot 1 got fourth. We first create a script file, let's name it `run.sh`, and inside it we put in

```
#!/bin/bash

results=$(run_match $1 $2 $3 $4)
```
this will store that result printout of `[0, 2, 3, 1]` into the `results` bash variable given bot paths as arguments to `run.sh`. It is equivalent to running `run.sh path/to/bot0 path/to/bot1 path/to/bot2 path/to/bot3`

Now, to connect this with Dimensions and its other features, we need to first `echo` a keyword `D_MATCH_FINISHED` and then `echo $results`, so now our script becomes


```
#!/bin/bash

results=$(run_match $1 $2 $3 $4)
echo D_MATCH_FINISHED
echo $results
```

### Step 2

This is the last and also only section that requires any javascript/typescript for custom designs. Let us create a file called `run.js`. 

We need to now create a custom Dimensions `Design` instance through the function `Dimension.Design.createCustom` and pass in three things, a path to `run.sh`, the arguments to `run.sh` to run a match, and a `resultHandler`. The result handler is a function that returns the match results based on what is printed out by `run.sh`. The following is a sample implementation that does all of this.

```js
const Dimension = require('dimensions-ai');
let myCustomDesign = Dimension.Design.createCustom('myCustomDesign', {
  resultHandler: (res) => {
    let ranks = JSON.parse(res[0]) // res[0] will equal the string "[0, 2, 3, 1]" or the first line printed out after echo D_MATCH_FINISHED
    // ranks now equals [0, 2, 3, 1] as a JS array
    ranks = ranks.map((info, index) => {
      return {
        agentID: info.agentID,
        rank: index + 1
      }
    });
    return {ranks: results}
  },
  command: 'path/to/run.sh',
  arguments: ['D_FILES']
});
```

The `resultHandler` in particular receives an array `res`, of which `res[i]` is equal to the `(i+1)th` line of output printed after `echo D_MATCH_FINISHED`. Notice that in arguments, we don't pass in the paths to the bot files, we passed a [DynamicDataString](https://stonet2000.github.io/Dimensions/enums/_matchengine_index_.matchengine.dynamicdatastrings.html), which under the hood is replaced by data relevant to a match. For example, `'D_FILES'` will unroll into a space separated list of paths to all the bot directories/files corresponding to participating bots. There are several other dynamic data strings that provide other data points such as bot names, match ID etc.

Note that the result handler provided here also adheres to the [Trueskill Results](https://stonet2000.github.io/Dimensions/interfaces/_tournament_ranksystem_index_.ranksystem.trueskill.results.html) and [ELO Results](https://stonet2000.github.io/Dimensions/interfaces/_tournament_ranksystem_index_.ranksystem.elo.results.html) interface, and can be plugged in for use in a Tournament.

### Step 3

Now that you have a custom Dimension `Design` called `myCustomDesign`, you can create a Dimension that works the same way as any other Dimension as usual:

```js
let myDimension = Dimension.create(myCustomDesign, myDimensionConfigs);
```
and it works exactly the same as it would if you use a non custom Dimension Design. You can run matches, tournaments, add in a backing Database and/or Storage plugin and run on the cloud even.

### Examples

This is a list of sample code/repositories that make use of the Custom Design feature of Dimensions:

Halite 4 - In this [repo](https://github.com/StoneT2000/Halite-4-Tournament-Runner), the files `run.sh` and `run.js` do exactly what this guide does, and wrap the [Halite 4 AI Competition](https://www.kaggle.com/c/halite) with Dimensions, enabling you to run a tournament with ease.