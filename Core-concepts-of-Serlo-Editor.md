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

The content in the editor can be divided into a hierarchy of blocks. Every text block, image, geogebra applet and so on is its own block within the content. We call those blocks "plugins". Plugins can be nested within each other. A multimedia plugin for example can contain a text plugin on the left and an image plugin on the right. 

A plugin is always defined by a `PluginState` and a `PluginConfig` and the `PluginComponent`. 

- `PluginState`: contains the content of the plugin, e.g. for sc-mc these are answers of the exercise. The content is read from the Redux store or the database. 
- `PluginConfig`: contains global configuration options or defaults for the plugin, e.g. default feedback if no feedback defined in PluginState.
- `PluginComponent`: The React component rendering the plugin

## Plugin configuration

Plugins can be configured to behave & look differently. For each plugin type there is a default configuration which is set in the `config` property at startup and serves as a base configuration for all instantiated plugin components of that type. See `.../serlo-editor/plugins/[plugin type]/index.tsx`. 

Plugins need to be configured differently in certain cases. For example, the text plugin in the header of a box plugin should not allow the user to create lists. 

Ways to customize the configuration: 
- When a plugins default (state, config, component)-triplet are created at startup, the  state can also contain default configuration for the nested plugins. A box plugin for example can configure its text plugin in the box title to now allow lists in the title. See `createBoxState` in `.../serlo-editor/plugins/box/index.tsx` 
- You can pass configuration as a prop to the `SubDocument` component using prop `pluginProps.config`. This is usually done through `ChildStateType.render({ config: ... })`. This function is for example called when rendering the box plugin title. It takes a configuration object, merges it with the initial configuration and instantiates a new `SubDocument` component passing the merged configuration.

In the end, a newly instantiated plugin component (for example `BoxEditor`) will receive the resulting configuration as a prop and change its look & behavior accordingly. 

## Serialized / Deserialized state

<!-- Check if this is correct -->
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

## Creating a New Plugin in the Editor

Creating a new plugin for the editor involves several steps. These steps ensure the plugin is recognized, initialized, rendered, and serialized correctly. A full example PR can be seen here https://github.com/serlo/frontend/pull/2768, meanwhile the documentation below will walk you through the changes step by step.

### Step 1: Add plugin name to `EditorPluginType` enum

Located in `serlo-editor-integration/types/editor-plugin-type`:

```tsx
export enum EditorPluginType {
  // ....
  Article = 'article',
  Audio = 'audio',
  // ...
}
```

### Step 2: Create your plugin config and component

Create a new folder within serlo-editor/plugins and export your component.

```tsx
export type AudioProps = EditorPluginProps<AudioPluginState>
export type AudioPluginState = typeof audioState

export const audioPlugin: EditorPlugin<AudioPluginState> = {
  Component: AudioEditor,
  config: {},
  state: audioState,
}
```


### Step 3: Register the Plugin in `create-plugins.tsx`

Add your new plugin to the `create-plugins.tsx` file. 

```tsx
  {
    type: EditorPluginType.Audio,
    plugin: audioPlugin,
    visibleInSuggestions: true,
    icon: <IconAudio />,
  },
```

This should already allow your plugin to be selected when clicking the plus in the edit mode of the editor, or when typing `/Audio` in a new line.


### Step 4: Extend `frontend-node-type.ts`
Extend the existing types to accommodate your plugin. 

For example:

```tsx
// In frontend-node-type.ts
export type FrontendAudioNode = EditorAudioPlugin & {
  type: FrontendNodeType.Audio;
  children?: undefined;
  pluginId?: string;
  src: string;
};
```

Then add it to the appropriate Node type. As this particular plugin doesn't have to render a slate editor, it is considered a void node `FrontendVoidNode`.

### Step 5: Update Article Renderer (`article-renderer.tsx`)

Include your plugin in the `src/schema/article-renderer.tsx` file so that it can be properly rendered in articles.

### Step 6: Serialize Plugin State in `convert-edtr-io-state.tsx`

You'll need to add some code that converts your plugin's state for serialization. Modify the `convert-edtr-io-state.tsx` file as follows:

```tsx
if (node.plugin === EditorPluginType.Audio) {
  if (!node.state.src) {
    // here we simply remove the plugin from being rendered if no URL was provided
    return []
  }

  return [
    {
      type: FrontendNodeType.Audio,
      src: node.state.src,
      pluginId: node.id,
      plugin: EditorPluginType.Audio,
      state: node.state,
    },
  ]
}
```


### Step 7: Add to `editor-plugins.ts` to fix type errors

Finally, add your plugin to the `types/editor-plugins.ts` file to complete its integration into the editor.

```tsx
export interface EditorAudioPlugin {
  plugin: EditorPluginType.Audio
  state: StateTypeSerializedType<AudioPluginState>
  id?: string
}

export type SupportedEditorPlugin =
  | EditorArticlePlugin
  | EditorAudioPlugin
```

### Step 8: Integrate with Multimedia Plugins (Optional)

If your plugin should be compatible within the multimedia plugin, add it to `plugins/multimedia/index.ts`.

### Step 9: Update Paste Handling in `paste-hack/editor.tsx` (Optional)

For better user experience, add copy-paste support for your plugin in the `StateDecoder` of `paste-hack/editor.tsx`.

