All of the tech used in this repository!

# Vue
We use Vue for our frontend codebase. For component files, we are fully embracing the [composition API](https://github.com/vuejs/composition-api). For new components, the composition API should be strictly used.

# TypeScript
Given the complexity of the application, TypeScript has been absolutely essential component of the codebase. Tests are hard to write for frontend applications (and JavaScript in general) so TypeScript helps ensure regressions do not occur. In the future, we will be looking to improve type checking in component files (e.g. using vetur's `templateInterpolationService`).

## Code Style Guide
Currently, we use the [TSLint](https://palantir.github.io/tslint/) code formatter. In the future, we will be migrating to ESLint for the entire codebase as TSLint is being deprecated.



