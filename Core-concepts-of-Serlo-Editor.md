# Core Concepts

## The term “editor”

An editor can mean different things regarding the context. They often refer to react components which are used in edit mode. There are
- _Slate editor_: The editor component of the slate library which we use to render and edit rich text inside the text-plugin
- _Serlo editor_: The react component of the whole editor we are writing in this project
- _Plugin editor_: The react component of a plugin used in edit mode, i.e. in the rows plugin there is a RowsEditor component which we call the “editor of the rows plugin”
- _SubDocument editor_: The react component which is called for each plugin (see term “SubDocument”) in editing mode. It uses the editor of each plugin as a child element. 

## EditorProvider, Document and InnerDocument

The Serlo editor can be instantiated in two ways:

1. Standard set-up: one editor instance
2. Special set-up with multiple editor instances or with multiple views on the same editor (e.g. a column layout with an editor left and a preview of the content on the right)

In Case 1 the [Editor component](https://github.com/edtr-io/edtr-io/blob/5a79f3df760418b64ba31a3c413eb802be1fe033/packages/public/core/src/editor.tsx#L59) (i.e. Serlo editor) is rendered which contains an ```InnerDocument``` with a defined scope. This ```InnerDocument``` contains the ```SubDocument``` component for each plugin.

```typescript
export function Editor<K extends string = string>(props: EditorProps<K>) {
  ...
  return <Provider store={store}>{renderChildren()}</Provider>

  function renderChildren() {
    const children = (
      <InnerDocument
        {...rest}
        scope={MAIN_SCOPE}
        editable={rest.editable === undefined ? true : rest.editable}
      />
  }
} 
```

```typescript
export function InnerDocument<K extends string = string>({
  ...
  return (
    <GlobalHotKeys
      allowChanges
      keyMap={hotKeysKeyMap}
      handlers={hotKeysHandlers}
    >
      <div style={{ position: 'relative' }}>
        <ErrorContext.Provider value={onError}>
          <DocumentEditorContext.Provider value={DocumentEditor}>
            <PluginToolbarContext.Provider value={PluginToolbar}>
              <RootThemeProvider theme={theme}>
                <PreferenceContextProvider>
                  <ScopeContext.Provider value={scopeContextValue}>
                    {renderChildren(id)}
                  </ScopeContext.Provider>
                </PreferenceContextProvider>
              </RootThemeProvider>
            </PluginToolbarContext.Provider>
          </DocumentEditorContext.Provider>
        </ErrorContext.Provider>
      </div>
    </GlobalHotKeys>
  )

  function renderChildren(id: string) {
    const document = <SubDocument id={id} />
    ...
    return (
      <React.Fragment>
        {document}
        {children}
      </React.Fragment>
    )
  }
}
```

In Case 2 an [EditorProvider](https://github.com/edtr-io/edtr-io/blob/5a79f3df760418b64ba31a3c413eb802be1fe033/packages/public/core/src/editor.tsx#L97) is rendered containing ```Documents``` with the same scope. Here ```Document``` serves solely as a wrapper for ```InnerDocument```. The ```InnerDocuments``` contain the ```SubDocument``` components for each plugin. This case was implemented for the SchulCloud.

```typescript
export function EditorProvider(props: EditorProviderProps) {
  ...
  const child = <Provider store={store}>{children}</Provider>
  if (omitDragDropContext) return child
  return <DndProvider backend={HTML5Backend}>{child}</DndProvider>
}
```

```typescript
export function Document<K extends string = string>(
  props: Omit<EditorProps<K>, 'initialState'> & {
    scope: string
  } & (
      | { mirror: true; initialState?: unknown }
      | { mirror?: false; initialState: EditorProps<K>['initialState'] }
    )
) {
  ...

  return <InnerDocument scope={scope} {...rest} />
}
```

```SubDocument```: Each plugin represents an entity / block which can be rendered independently. Thus we can say that each plugin represents a “sub document” (a child of a document). The sub document is the react component which renders a plugin. It contains the plugin-toolbar and the plugin settings. 

## SubDocument, Plugin-Toolbar and Plugin-Settings

Plugin-Settings

<img width="440" alt="Plugin-Settings" src="https://user-images.githubusercontent.com/43368821/216995808-ce21a3ca-09a3-443f-9885-aa0b5c263231.png">

Plugin-Toolbar

<img width="40" alt="Plugin-Toolbar" src="https://user-images.githubusercontent.com/43368821/216995441-a37c6489-cfb5-49d1-9295-c74d23798810.png">

Sub-Document (Plugin + Plugin-Toolbar)

<img width="601" alt="Sub-Document" src="https://user-images.githubusercontent.com/43368821/216994758-be18817d-8228-4e15-bef8-7940faf13658.png">

## Plugin

Each plugin describes a content type which can be used in the editor, e.g. single-choice multiple-choice (sc-mc) exercise. A plugin is always defined by a ```PluginState``` and a ```PluginConfig``` and the ```PluginComponent```. 

- ```PluginState```: contains the content of the plugin, e.g. for sc-mc these are answers of the exercise. The content is read from the Redux store or the database. 
- ```PluginConfig```: contains global configuration options or defaults for the plugin, e.g. default feedback if no feedback defined in PluginState.
- ```PluginComponent```: The React component rendering the plugin

## Serialized / Deserialized state

- _Serialized_ state: The plugin state as it is saved in the database (tree structure, aka JSON)
- _Deserialized_ state: The plugin state as it is used in the editor and the redux store (structure with links)

## Store
The redux store handles temporary changes to the documents and undo/redo. Whenever a change happens in the editor, an event is triggered and a so-called action is dispatched to the store. An action for a change is of the following form: 
```typescript 
{action: 'change', pluginId: 'xyz' }
```
where ```pluginId``` refers to the plugin where the change occurred. Actions are resolved by reducers who define how the state is transformed. 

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
