When working on __RecogitoJS__ or __Annotorious__, you will often run into situations where you will 
want to modify code in RecogitoJS/Annotorious, as well as in __recogito-client-core__. To make this
work, you have to `npm link` your local projects.

- Clone the [RecogitoJS](https://github.com/recogito/recogito-js) and/or 
  [Annotorious](https://github.com/recogito/annotorious) repositories
- Clone [this repository](https://github.com/recogito/recogito-client-core)
- Run `npm install` in all repositories to install dependencies
- Link your local clone of __recogito-client-core__, so that your code changes
  to recogito-client-core will be reflected in RecogitoJS/Annotorious

```shell
$ cd recogito-client-core
$ npm install 
$ npm link
$ cd ..

# Procedure for RecogitoJS is identical
$ cd annotorious
$ npm install
$ npm link @recogito/recogito-client-core

# Annotorious now uses your local clone of recogito-client-core
# instead of the latest published NPM package
$ npm start
```

