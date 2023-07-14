# Core Concepts

## The term “editor”

An editor can mean different things regarding the context. They often refer to react components which are used in edit mode. There are
- _Slate editor_: The editor component of the slate library which we use to render and edit rich text inside the text-plugin
- _Serlo editor_: The react component of the whole editor we are writing in this project
- _Plugin editor_: The react component of a plugin used in edit mode, i.e. in the rows plugin there is a RowsEditor component which we call the “editor of the rows plugin”

## Editor & InnerDocument

<!-- Add link to file -->
The `Editor` component (.../serlo-editor/core/editor.tsx) represents the entire Serlo editor. 

<!-- Add link to file -->
<!-- Add what InnerDocument does -->
Within is a `InnerDocument` component. 

## SubDocument, Plugin-Toolbar and Plugin-Settings

The entire document state is saved in a tree like structure. Each node has a plugin type and a state. In the box plugin for example, the state contains information like `boxType` but also a rows plugin for the box content. 

For each node in this document tree there is an entry in the `documents` array in the redux state.  

The component `SubDocument` takes an id of an entry in the `documents` array, obtains the plugin type and state from the redux state and renders this element. When this element contains other plugins as children, they will be rendered as well within their own `SubDocument` component. 

Each `SubDocument` in turn contains three elements ...
1. Plugin-Settings
2. Plugin-Toolbar
3. The editor of the plugin (e.g. `BoxEditor`)

<!-- Rename?  -->
... bundled by the `DocumentEditor` component. 

Plugin-Settings

<img width="440" alt="Plugin-Settings" src="https://user-images.githubusercontent.com/43368821/216995808-ce21a3ca-09a3-443f-9885-aa0b5c263231.png">

Plugin-Toolbar

<img width="40" alt="Plugin-Toolbar" src="https://user-images.githubusercontent.com/43368821/216995441-a37c6489-cfb5-49d1-9295-c74d23798810.png">

Sub-Document (Plugin + Plugin-Toolbar)

<img width="601" alt="Sub-Document" src="https://user-images.githubusercontent.com/43368821/216994758-be18817d-8228-4e15-bef8-7940faf13658.png">

## Plugin

Each plugin describes a content type which can be used in the editor, e.g. single-choice multiple-choice (sc-mc) exercise. A plugin is always defined by a `PluginState` and a `PluginConfig` and the `PluginComponent`. 

- `PluginState`: contains the content of the plugin, e.g. for sc-mc these are answers of the exercise. The content is read from the Redux store or the database. 
- `PluginConfig`: contains global configuration options or defaults for the plugin, e.g. default feedback if no feedback defined in PluginState.
- `PluginComponent`: The React component rendering the plugin

## Serialized / Deserialized state

- _Serialized_ state: The plugin state as it is saved in the database (tree structure, aka JSON)
- _Deserialized_ state: The plugin state as it is used in the editor and the redux store (structure with links)

## Store
The redux store handles temporary changes to the documents and undo/redo. Whenever a change happens in the editor, an event is triggered and a so-called action is dispatched to the store. An action for a change is of the following form: 
```typescript 
{action: 'change', pluginId: 'xyz' }
```
where `pluginId` refers to the plugin where the change occurred. Actions are resolved by reducers who define how the state is transformed. 

<img width="400" alt="Redux-logic" src="https://user-images.githubusercontent.com/43368821/216997324-081224c7-af73-4dea-b952-b7ee6dc2319c.gif">

In the redux store, we store the list of plugins, the documents as records, the focus, a clipboard (used for copy and paste) and a history. Combining the initialState of the history and the actions on the undoStack and the redoStack allows us to compute the current state. 

```typescript
type Plugin = { Component: React.Component, state: State, config: {} }

export interface ScopeState {
  plugins: {
    defaultPlugin: string
    plugins: Record<string, Plugin>
  }
  documents: Record<string, DefaultState>
  focus: string | null
  root: string | null // atm. always 'root'
  clipboard: DocumentState[]
  history: HistoryState 
}

export interface HistoryState {
  initialState?: {
	documents: ScopeState['documents']
  }
  undoStack: PureAction[][] 
  redoStack: PureAction[][]
  pendingChanges: number
}
```
