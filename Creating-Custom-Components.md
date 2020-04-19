__!!! work in progress - just a draft doc with notes for now !!!__

# Setting up the development environment

- Clone [RecogitoJS](https://github.com/recogito/recogito-js) and/or 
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

# Understanding Editor Widgets



