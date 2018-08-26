Have you made your edits and want to make an installer file? Here is the guide for that.
# Preparation
Do these steps before packaging.
## Install
You must [install](https://github.com/heb12/heb12/wiki/Installation) the program before packaging it.
## Reset Data
You need to run the reset() function before packaging to reset localStorage changes that you would have made simply by running `yarn start`. 
1. Run `yarn start`
1. Press `Ctrl`+`SHIFT`+`I` at the same time
1. Type `reset()` and press enter

You should then see the message `Sucessfully reset localStorage`. You may now proceed.
## Required Packages
You must have these installed for the packaging to work.
### Node.js
You have to have Node installed even to run the program, so you probably already have it installed. If not, refer [here](https://nodejs.org/en/).

The version of NPM must be greater or equal than 5.1.1.
### Yarn
Yarn is used for running the `dist` script. Get it [here](https://yarnpkg.com/en/docs/install).
### Notes for Linux
If you are packaging on Linux, make sure you have the following installed:
#### rpmbuild
RPM is short for "Red Hat Package Manager", and is used as the package manager for Red Hat based distributions such Fedora, RHEL, and CentOS. Since you are packaging for those distributions, the package `rpmbuild` must be installed on your system. 

#### Snapcraft
To be able to make the snap package you must install snapcraft. To install snapcraft you must have the snapd package installed on your system. Then install snapcraft by running: `sudo snap install snapcraft --classic`. Note: only Ubuntu supports classic confinement for snap packages.

If you are running a Debian based distribution, run `sudo apt install rpm`.
### Others
Everything else you need is already listed in the package dependencies, so just run `yarn install` and you will have them. Here is a list for reference.
* Electron
* Electron builder 

# Packaging
Make sure you are in the `heb12` directory, then run `yarn dist`. The command will take little bit, but when it is done, there will be the installer files for your operating system in the `dist` directory.