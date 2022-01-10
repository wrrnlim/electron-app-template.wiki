Welcome to the electron-app-template wiki! Here, I will detail what I did to create this template, and hopefully help you understand what the code does. This guide will go over the following:

- [npm basics](#npm-basics)
- [Electron app setup](#electron-app-setup)
- [Auto Updater](#auto-updater)
- [Building the app](#building-the-app)
- [GitHub Releases](#github-releases)

Alternatively, the official [Electron Quick Start Guide](https://www.electronjs.org/docs/v14-x-y/tutorial/quick-start) gives a better in-depth starting point for Electron apps.

*Note: I am in no way an Electron expert. Outlined are the steps that have worked for me on Windows. Please let me know if there are better ways to achieve any of the steps below!*

## npm basics

I have used `npm` for this project.

[npm](https://www.npmjs.com/) is a package manager which handles the packaging of your project's dependencies. It utilizes a `package.json` file in your project to store information about your project, such as name, version, author, dependencies, and other build information. `npm` can be installed along with [nodejs](https://nodejs.org/).

Other package managers can be used, such as [yarn](https://yarnpkg.com/).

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

## Github Releases