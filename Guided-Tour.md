__recogito-client-core__ is a utility module that includes core functionality for the 
[RecogitoJS](https://github.com/recogito/recogito-js) and [Annotorious](https://github.com/recogito/annotorious) 
annotation libraries. recogito-client-core does not...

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
- __WebAnnotation__
- __TextAnnotator__ is a React component that forms the head of RecogitoJS or RecogitoJS-based customized 
  text annotation applications. It holds application state and instantiates: a) the __Highlighter__, which
  is responsible for rendering text highlights; b) the __SelectionHandler__ which handles text selection; 
  c) the __RelationsLayer__ for rendering and drawing relationship arrows; and d) the Editor popup that opens
  when an annotation is selected.

## 📁 editor

## 📁 highlighter

## 📁 selection

## 📁 relations

## 📁 utils

# 📁 test

# 📁 themes


