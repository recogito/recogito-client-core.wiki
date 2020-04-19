To contribute to __recogito-client-core__, simply fork [our repository](https://github.com/recogito/recogito-client-core) and hack away. We welcome pull requests - both for our code, as well as for our documentation!

## Build Instructions

- Clone the repository
- Run `npm install` to download project dependencies
- Run `npm test` to run the unit tests
- Run `npm run build` to build a distribution bundle
- The distribution files will be in the `dist` folder

Want to learn how to find your way around in the source code? Read our [Guided Tour of the Codebase](https://github.com/recogito/recogito-client-core/wiki/Guided-Tour).  

## Linking to RecogitoJS or Annotorious

When working on the RecogitoJS or Annotorious codebase, you may often run into situations where you will 
have to modify both RecogitoJS/Annotorious and __recogito-client-core__ at the same time. In this case,
it makes sense to override `@recogito/recogito-client-core` as external project dependency, and instead
link to your own local copy for __recogito-client-core__. You can do this with [npm link](https://docs.npmjs.com/cli/link.html).

```shell
$ cd recogito-client-core
$ sudo npm link
``` 
 
This will create a symlink in the global folder. Next, link your project to the global symlink:

```shell
$ cd annotorious
$ npm link @recogito/recogito-client-core
```

In this example, your local Annotorious project no longer uses the version of __recogito-client-core__ 
published on the NPM registry, but your own local copy of __recogito-client-core__ instead.