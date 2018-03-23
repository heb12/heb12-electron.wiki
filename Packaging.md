Have you made your edits and want to make an installer file? Here is the guide for that.
# Requirements
You must have these installed for the packaging to work.
## Node.js
You have to have Node installed even to run the program, so you probably already have it installed. If not, refer [here](https://nodejs.org/en/).
## Yarn
Yarn is used for running the `dist` script. Get it [here](https://yarnpkg.com/en/docs/install).
## Others
Everything else you need is already listed in the package dependencies, so just run `npm install` and you will have them. Here is a list for reference.
* Electron
* Electron builder 
# Packaging
Make sure you are in the `bible-electron` directory, then run `yarn dist`. The command will take little bit, but when it is done, there will be the installer files for you operating system in the `dist` directory.