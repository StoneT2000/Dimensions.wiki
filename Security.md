Running a competition requires security because you often will have to handle third-party code when running AI code from other people.

This section is dedicated to security suggestions and how to use `secureMode` in dimensions to make it hard for malicious activity to occur.

## Setting up secureMode

To get `secureMode` working, you will need to be working on a MacOS or Linux platform. Windows is not supported at the moment. The two requirements right now is restricted bash and setting up a user called `dimensions_bot`

### Setting up Restricted Bash

You will also need to install restricted bash, which you can check by typing `rbash` into your console and seeing if you get a bash prompt. If you type `cd` and it says `cd: restricted`, then you have a successfully working rbash.

For MacOS, rbash is typically not installed and so you will need to create it. To do so, do the following:
```sudo ln -s /bin/bash /usr/local/bin/rbash```
If prompted, you will be required to enter your password.

Now typing `rbash` into your console will bring up restricted bash.

### Setting up the user

You will also need to create a new user called `dimensions_bot`. This is simple to do on Linux, simply run the following

```
sudo useradd dimensions_bot
```

For MacOS, the easiest way is to go to System Preferences > Users & Groups. Then click the + button and type in a full name and account name of `dimensions_bot` and give it any password you want.

We will also need to set the bash for `dimensions_bot` by running

```
chsh -s /bin/rbash dimensions_bot
```

change `/bin/rbash` to `/usr/local/bin/rbash` or to where ever `rbash` located at.

If you get an error about a `non-standard shell`, edit `/etc/shells` and add the line `/bin/rbash` or `/usr/local/bin/rbash` or to where ever rbash is located at.

## Best Practices
### General

Ensure that you run any match and tournament as `sudo` and set `secureMode` to `true`. Furthermore, to limit the kind of system commands available to bots at runtime, make sure to create a folder with a limited set of binaries they can run such as `cp, ls, mv` and any other commands necessary for installing files and packages such as `npm` for javascript, `gcc/g++` for C/C++. A quick command to add commands available for `dimensions_bot` such as `cp` is to run
```bash
sudo ln -s $(which cp) /path/to/restricted/binaries
```

Then, change or create a `.bash_profile` file for the `dimensions_bot` user in their home directory to have the following:
```
#!/bin/bash
PATH=/path/to/restricted/binaries
export PATH
```
And ensure that the `dimensions_bot` user can't change the `.bash_profile` by running 
```
sudo chown root:root .bash_profile
```
on Linux or 
```
sudo chown root:staff .bash_profile
```
on MacOS

### Custom Design Best Security Practices

`secureMode` should be set to `true`, and recall that this means you will need to run any match and tournament as `sudo`. Commands provided in the override options of a custom designs will be called by the root user, so ensure that the match is run as the `dimensions_bot` user using `sudo -H -u dimensions_bot run_cmd arg1 arg2`

There is limited amount of security dimensions can provide to custom designs, the most of which dimensions can do is keeping player bot code safe from other bots of being find and read/write them through system calls like `ls, cd, cat` etc. 