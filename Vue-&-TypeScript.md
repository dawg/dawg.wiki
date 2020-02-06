We use Vue along with TypeScript for our frontend codebase. For component files, we are currently using a mixture of [class components](https://github.com/vuejs/vue-class-component) and [composition API](https://github.com/vuejs/composition-api). 

Given the complexity of the application, TypeScript has been absolutely essential component of the codebase. Tests are hard to write for frontend applications and JavaScript in general so TypeScript helps ensure regressions do not occur. In the future, we will be looking to improve type checking in component files (e.g. using the composition API for **100%** of components).

# Code Style Guide

Currently, we follow the TSLint code formatter:

[TSLint](https://palantir.github.io/tslint/)

We will be migrating to ESLint when TSLint is officially deprecated.