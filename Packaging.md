Have you made your edits and want to make an installer file? Here is the guide for that.
# Preparation
Do these steps before packaging.
## Download
<pre>
$ git clone https://github.com/heb12/heb12.git
$ cd heb12
$ npm install # or yarn install
</pre>
Then you can run the program with `npm run start` or `yarn start`.

## Required Packages
You must have these installed for the packaging to work.
### Node.js
You have to have Node installed even to run the program, so you probably already have it installed. If not, refer [here](https://nodejs.org/en/).

The version of NPM must be greater or equal than 5.1.1.
### Yarn
Yarn is used for running the `dist` script. Get it [here](https://yarnpkg.com/en/docs/install).
### Notes for Linux
If you are packaging on/for a GNU/Linux based distribution, pay special attention to the "build" section of `package.json`, especially this section:
```
...
"linux": {
  "target": [
    "AppImage",
      "deb",
      "rpm",
      "snap"
    ],
...
```
By default, files for Debian-based distributions, RPM-based distributions, and Snapcraft. However, if you want to make a package for just one of those, you can simply remove them from the relevant section in `package.json` instead of having to install `rpmbuild` or other unnecessary dependencies. 

#### rpmbuild
RPM is short for "Red Hat Package Manager", and is used as the package manager for Red Hat based distributions such Fedora, RHEL, and CentOS. Since you are packaging for those distributions, the package `rpmbuild` must be installed on your system.

E.g., if you are running a Debian based distribution, run `sudo apt install rpm`.

#### Snapcraft
To be able to make the snap package you must install snapcraft. To install snapcraft you must have the snapd package installed on your system. Then install snapcraft by running: `sudo snap install snapcraft --classic`. Note: only Ubuntu supports classic confinement for snap packages.

### Others
Everything else you need is already listed in the package dependencies, so just run `yarn install` and you will have them. Here is a list for reference.
* Electron
* Electron builder 

# Packaging
Make sure you are in the `heb12` directory, then run `yarn dist`. The command will take little bit, but when it is done, there will be the installer files for your operating system in the `dist` directory.