To build your own extensions for the editor popup you need to familiarize yourself with some basics:

- The [W3C Web Annotation](https://www.w3.org/TR/annotation-model/) concept of __annotation bodies__
- Editor __widgets__ and how they relate to annotation bodies

# Annotation Bodies

[[images/recogito-editor-example.png]]

In the terminology of the  [W3C Web Annotation](https://www.w3.org/TR/annotation-model/) spec, an 
annotation consists of multiple __bodies__, data structures that each represent one piece of the
annotation. For example, if an annotation consists of one comment and multiple tags, then each is 
encoded as one body in the data structure.

In order to indicate the type of body, the W3C model defines a `type` field, and an extra (optional) 
`purpose` field. For example, tags and comments are both of type `TextualBody`, but with different 
purposes - `commenting` and `tagging`.

```
{ 
  "@context": "http://www.w3.org/ns/anno.jsonld",
  "id": "#ce0ed291-766b-4763-8e91-90ce1d04e706",
  "type": "Annotation",
  "body": [{
    "type": "TextualBody",
    "value": "This is a comment",
    "purpose": "commenting"
  }, {
    "type": "TextualBody",
    "value": "A Tag",
    "purpose": "tagging"
  }, {
    "type": "TextualBody",
    "value": "Another Tag",
    "purpose": "tagging"
  }],

  ...

}
```

# Editor Widgets


...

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
  onCancel={this.onCancelAnnotation}>
  <CommentWidget />
  <TagWidget />
</Editor>
```

When an application instantiates an editor, it can choose the __widgets__ to use by appending
them as children (see above). The standard layout in RecogitoJS and Annotorious is an editor with two 
widgets: the [CommentWidget](https://github.com/recogito/recogito-client-core/blob/master/src/editor/widgets/comment/CommentWidget.jsx) and the
[TagWidget](https://github.com/recogito/recogito-client-core/blob/master/src/editor/widgets/tag/TagWidget.jsx).


The way things work is that the editor is just a container for any number of "widgets". Each widgets gets the annotation (#W3C #WebAnno standard) and renders whatever parts it's concerned with.

E.g. the tag widget takes care of all TextualBody nodes with purpose=tagging, the comment widget handles TextualBody nodes with purpose=commenting or replying, and so on. In other words: each widget is a GUI component for specific #WebAnno standard body types.

Want to support a new type of body? Make a widget for it and attach it to the editor!

