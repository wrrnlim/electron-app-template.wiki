Welcome to the electron-app-template wiki! Here, I will detail what I did to create this template, and hopefully help you understand what the code does. This guide will go over the following:

- [npm basics](#npm-basics)
- [Electron app setup](#electron-app-setup)
- [Auto Updater](#auto-updater)
- [Building the app](#building-the-app)

Alternatively, the official [Electron Quick Start Guide](https://www.electronjs.org/docs/v14-x-y/tutorial/quick-start) gives a better in-depth starting point for Electron apps.

*Note: I am in no way an Electron expert. Outlined are the steps that have worked for me on Windows. Please let me know if there are better ways to achieve any of the steps below!*

Terminal commands used are bash commands. I used [git bash](https://git-scm.com/) on Windows.

## npm basics

I have used `npm` for this project.

[npm](https://www.npmjs.com/) is a package manager which handles the packaging of your project's dependencies. It utilizes a `package.json` file in your project to store information about your project, such as name, version, author, dependencies, and other build information. `npm` can be installed along with [nodejs](https://nodejs.org/).

Other package managers can be used, such as [yarn](https://yarnpkg.com/).

In an npm `package.json` file, you will a `scripts` section with `"test": "echo \"Error: no test specified\" && exit 1"`. Delete the test script and replace it with `"start": "electron ."`. Now, when you use `npm start` in your terminal, npm will run `electron .` to run your Electron app.

You can use `npm install` from any project with a `package.json` file to install all dependencies for the project.

## Electron app setup

To start an npm project:

```shell
$ npm init
```  

Add the `-y` flag to skip initialization prompts.  

Then add Electron as a dev dependency:

```shell
$ npm i electron@13.5.1 --save-dev --save-exact
```

Here, we are using Electron version 13.5.1. You may use another version, but the template may need to be altered as functions differ between major versions. `--save-dev` saves Electron as a dev dependency within `package.json` and `--save-exact` ensures that `npm` will always use version 13.5.1 of Electron.

Next, we will need to add [electron-builder](https://github.com/electron-userland/electron-builder) as a dev dependency as well. This enables the app to be built with a single command.

```shell
$ npm i electron-builder --save-dev
```

Finally, we add [electron-updater](https://www.npmjs.com/package/electron-updater) as a dependency.

```shell
$ npm i electron-updater --save
```

Here, we use `--save` instead of `--save-dev` as electron-updater will run as part of the built app (when the user checks for updates), and not only during development.

In this repository, `index.js` is the main process: the code related to Electron that creates windows, menu bar, etc. View the comments in the code to see what each part does, and visit the official [quickstart guide](https://www.electronjs.org/docs/v14-x-y/tutorial/quick-start) for more details.

## Auto updater

The auto-updater uses the [electron-updater](https://www.npmjs.com/package/electron-updater) module to check app version against GitHub Releases, and updates the app if necessary. It will only work on public GitHub repositories. If you want to keep your source code private, you can create your releases on a separate public repository, as outlined [below](#private-repository-workaround).

Import the module at the top of `index.js`:

```js
const { autoUpdater } = require("electron-updater");
```

then add the following code:

```js
autoUpdater.on('checking-for-update', () => {
    showStatus('Checking for update...');
})
autoUpdater.on('update-available', (info) => {
    showStatus('Update found! Installation will begin shortly.');
})
autoUpdater.on('update-not-available', (info) => {
    showStatus('You have the newest version!');
})
autoUpdater.on('error', (err) => {
    showStatus('Error in auto-updater. ' + err);
})
autoUpdater.on('download-progress', (progressObj) => {
    showStatus('Downloading: ' + progressObj.percent.toFixed(2) + '%');
})
autoUpdater.on('update-downloaded', (info) => {
    showStatus('Update downloaded. Restart the app to apply update.');
});
```

`showStatus()` is a function that sends the status string to where you want to display it. In this example, it sends the status to `update.js` renderer process via IPC communication. `autoUpdater.on()` listens for an event from `autoUpdater`. For example, when an `update-available` event is detected, it will run the callback function in `autoUpdater.on('update-available', (info) => ...)`.

GitHub Releases are created automatically (as a draft release) when you [build the app](#building-the-app).

### Private repository workaround

If you want to keep your source code private, you can create your releases on a separate public repository. Specify your release repository by changing `"build":{"appId"}` in `package.json`:

```json
"build":{
    "appId":"com.github.username.repository-name"
}
```

## Building the app

To build the app, we need the following in `package.json`:

```json
"build": {
    "appId": "com.github.wrrnlim.electron-app-template",
    "win": {
        "icon": "assets/icons/icon.ico",
        "target": "nsis"
    },
    "nsis": {
        "oneClick": false
    },
    "directories": {
        "buildResources": "assets",
        "output": "release" // optional, to change build directory
    }
}
```

Replace `wrrnlim` with your GitHub username and `electron-app-template` with the link to your public repository where releases will be made. You can set your icon path in `icon`, and change your build directory in `output`. The default build directory is `dist`. Note that for `.png` icons, the minimum size is 256x256px.

Add a product name if you like, and remember to change version number on new builds. The product name will be used to create the program folder when users install your app, so make sure it does not include any illegal folder names (eg :, *, etc):

```json
  "name": "electron-app-template",
  "productName": "Electron App Template",
  "version": "2.0.0",
```

Next, add the following to the `scripts` section in `package.json`. This will use electron-builder to build your app:

```json
"scripts": {
    "start": "electron .",
    "publish": "electron-builder -p always"
},
```

### GitHub Releases

Electron-builder also creates a draft release in your repository. It will require a GitHub [Personal Access Token (PAT)](https://github.com/settings/tokens/) with `repo` scope to do so. Once you create your token, set it in your terminal's environment variables using: 

```shell
$ export GH_TOKEN="<YOUR_TOKEN_HERE>"
```

Keep your PAT in a safe location. You will need to set it in your environment varibales everytime you want to build the app. Ensure that there are no releases or draft releases in you repository with the same version as the title. You can now build the app using:

```shell
$ npm run publish
```

Head to your repository's "Releases" page, and you will find your draft release with an installer and other assets uploaded. Edit the release to publish it. These releases are what the auto-updater checks for when checking for updates.

***

Congratulations! You should now have a working (basic) Electron app with auto-updates! 