DAWG is a DAW built using [Electron](https://www.electronjs.org/) and the [Web Audio API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API). The following guide will show you how to get DAWG running locally, point you in the direction of some of the key resources to understanding the structure of the application, and also link you to some other useful resources.

![DAWG Circa 2019](https://camo.githubusercontent.com/9799b5dc1c440b26b15bebc220954e121b90787d/68747470733a2f2f692e6962622e636f2f715252565277682f696d6167652e706e67)
> A screenshot of DAWG circa 2019.

# Basics
## Prerequisites

First, you'll have to make sure you have `Node` and `npm` installed correctly (see `package.json` for version information). If not installed, we recommend the following steps to getting them set up.

1. Install [Node Version Manager (NVM)](https://github.com/creationix/nvm#install-script)
2. Install [Node and npm using NVM](https://github.com/creationix/nvm#usage)

Although these instructions use `npm`, `yarn` can also be used if desired.

## Installing Dependencies
Install the dependencies using the following command.
```
npm i  # same as "npm install"
```


Sometimes, you may need to run this as well!
```
npx electron-builder install-app-deps
```

## Development
Application development occurs in `Electron`. To start the `Electron` application in development mode, use this command.
```
npm run serve
```

## Building
The following command will build `DAWG` for your current operating system. It is not very easy to build cross-platform. As such, we use `Travis CI` to build for `Linux`, `MacOS`, and `Windows` at the same time. See the `.travis.yml` file for more information.
```
npm run build
```

## Testing
Currently, there is a small unit suite available. These tests make use of [Vue Test Utils](https://vue-test-utils.vuejs.org/) and can be initiated using the following command.
```
npm run test:unit
```

## Releasing
As mentioned in the building section, releases use `Travis CI`. More information about this process can be found in the following link:

[How to Deploy](https://www.notion.so/How-to-Deploy-7fc0aac2050045a1acae93655b4d0d04)

# Required Reading
Once you have your development environment running, It will be important to familiarize yourself with the structure of DAWG. The following is an incomplete list of the most important things to read.  
[↳ Architecture](https://www.notion.so/Architecture-7f4c3d2d759948dc976faf157defc2de)  
[↳ RFCs](https://www.notion.so/RFCs-86912d0268284482bca8083291416a41)  
[↳ Development Lifecycle ](https://www.notion.so/Development-Lifecycle-744f6f61cb404ea69cb57de417a80baf)  