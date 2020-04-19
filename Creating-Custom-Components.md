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

The [Editor](https://github.com/recogito/recogito-client-core/blob/master/src/editor/Editor.jsx) 
is a [React](https://reactjs.org/) component that manages the popup that appears when an annotation
is created or selected in RecogitoJS or Annotorious. It handles some basic general concerns (like
popup positioning and managing the editing state), and provides an API to the outside world for listening 
to annotation create, update and delete events, but is otherwise just a shell for __widgets__.

```jsx
<Editor
  wrapperEl={this.props.wrapperEl}
  annotation={this.state.selectedAnnotation}
  bounds={this.state.selectionBounds}
  onAnnotationCreated={this.onCreateOrUpdateAnnotation('onAnnotationCreated')}
  onAnnotationUpdated={this.onCreateOrUpdateAnnotation('onAnnotationUpdated')}
  onAnnotationDeleted={this.onDeleteAnnotation}
  onCancel={this.onCancelAnnotation}
>
  <CommentWidget />
  <TagWidget />
</Editor>
```

When an application instantiates an editor, it can choose the __widgets__ to use by appending
them as children (see above). The standard layout in RecogitoJS and Annotorious is an editor with two 
widgets: the [CommentWidget](https://github.com/recogito/recogito-client-core/blob/master/src/editor/widgets/comment/CommentWidget.jsx) and the
[TagWidget](https://github.com/recogito/recogito-client-core/blob/master/src/editor/widgets/tag/TagWidget.jsx)
(which are both part of recogito-client-core).



