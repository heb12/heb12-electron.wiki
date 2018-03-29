These instructions are for installing the latest version from the master branch for development purposes. The code may be unstable and otherwise unsuitable for normal use.
# Requirements
[Node.js](https://nodejs.org/en/) is the main requirement, all other dependencies required for installing are installed via Node. 

Yarn is what is used now instead of Node (Yarn still requires Node.js, so don't forget to install Node!). Get it [here](https://yarnpkg.com/en/docs/install).

If you are running Windows, install [Git for Windows](https://gitforwindows.org/) if you haven't already.

If you are running OS X, install Git from [here](https://sourceforge.net/projects/git-osx-installer/).
# Installation
Run these commands to install the newest version for testing and building.
<pre>
$ git clone https://github.com/masterofthetiger/bible-electron.git
$ cd bible-electron
$ yarn install
</pre>
Then you can run the program with `yarn run`.