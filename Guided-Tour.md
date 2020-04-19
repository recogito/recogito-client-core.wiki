__recogito-client-core__ is a utility module with core classes, functions and user interface components
for building web annotation tools. 

__recogito-client-core is not - and does not include - an actual application!__ If you are looking for a 
ready-to-use annotation system, to just drop into your web page or app, you are probably looking for 
[RecogitoJS](https://github.com/recogito/recogito-js) (for HTML and texts) or 
[Annotorious](https://github.com/recogito/annotorious) (for images), which both use recogito-client-core 
under the hood. If, however, you are looking to build your own annotation tool from scratch, or want to 
extend RecogitoJS or Annotorious with your own components, then you've come to the right place.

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
Above is a (simplified and abbreviated) overview of the __recogito-client-core__ project layout. 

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

## 📁 selection

## 📁 relations

## 📁 utils

# 📁 test

# 📁 themes


