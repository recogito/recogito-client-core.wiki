__recogito-client-core__ is a JavaScript module containing common base functions, classes and components
for the [RecogitoJS](https://github.com/recogito/recogito-js) and 
[Annotorious](https://github.com/recogito/annotorious) annotation libraries. The code is written mostly in 
vanilla JavaScript, with a bit of [React](https://reactjs.org/) mixed in for the editor popup. To reduce 
bundle size, recogito-client-core uses [Preact](https://preactjs.com/).

Below is a (simplified and abbreviated) overview of the __recogito-client-core__ project layout. 

``` 
- /src
  |- /editor
  |  |- /widgets
  |  |  |- /comment
  |  |  |- CommentWidget.jsx
  |  |  |- /tag
  |  |  |- TagWidget.jsx
  |  |- Editor.jsx
  |  |- setPosition.js
  |- /highlighter
  |- /relations
  |- /selection
  |- /utils
  |- TextAnnotator.jsx
  |- WebAnnotation.js
  |- index.js
- /test
- /themes
  |- /default
  |- theme.scss
```

# 📁 src

The project source folder. 

- __index.js__ is the main exports file for the module
- __WebAnnotation__ is a convenience class for working with 
  [W3C Web Annotations](https://www.w3.org/TR/annotation-model/)
- __TextAnnotator__ is a React component that forms the head of RecogitoJS (or other RecogitoJS-based 
  custom text annotation tools). It holds application state and instantiates: a) the __Highlighter__, 
  responsible for rendering text highlights; b) the __SelectionHandler__, which handles text selection; c) the
  __RelationsLayer__ which contains code for rendering and and interactive drawing of relationship arrows
  on text annotatations; and d) the Editor popup that opens when an annotation is selected.

## 📁 editor

## 📁 highlighter

The __Highlighter__ is responsible for rendering annotation highlights in text.

## 📁 selection

The __SelectionHandler__ manages text selection behavior. The __Selection__ is a helper class that represents a __WebAnnotation__ in pre-created state.

## 📁 relations

The __relations__ folder contains the implementation of the SVG relationship drawing feature.

## 📁 utils

# 📁 test

Unit tests.

# 📁 themes

Contains the styles in [Sass](https://sass-lang.com/) format.