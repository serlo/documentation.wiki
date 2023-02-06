# Introduction

The Serlo editor is a tool to create content with different content types, such as an article with images and exercises. Within the Serlo environment it is embedded in the frontend and communicates through the API with the database where the content is stored. The editor consists of stand-alone plugins for the different content types and a store to implement the undo-redo logic and to keep the editor state.
The editor is built using ```TypeScript``` and ```React```. The text plugin relies on the rich-text library ```SlateJS```. For the store redux and redux-saga is used.

# Reading Material
For introductory material for TypeScript and React, consult our [documentation](https://github.com/serlo/documentation/wiki/Resources-for-new-Programmers#typescript).

## Redux and redux-saga
We use the ```redux``` library to save the state of the editor. Redux allows us to create a store for this purpose and dispatch actions to the store when changes arise in the editor. However, the limitation of redux is that it can implement pure actions, i.e. actions with no side effects. Application side effects like changes in a database cannot be implemented using Redux. This is why we use redux-saga which can also handle impure actions. We recommend to start the topic of state storage by reading through the [redux documentation](https://redux.js.org/introduction/getting-started) and then moving on to [redux-saga](https://redux-saga.js.org/docs/introduction/GettingStarted) and particularly the [concepts of generators and put, call](https://redux-saga.js.org/docs/basics/DeclarativeEffects) etc. For a more high-level introduction to the saga pattern, have a look at this [talk](https://www.youtube.com/watch?v=xDuwrtwYHu8).

## Slate
```SlateJS``` is a library for rich-text editing which is key to the text plugin of the editor. To get a first idea, we recommend the walkthroughs in their [documentation](https://docs.slatejs.org/). To see how we use slate in the Serlo editor, have a look at these [slides](
https://docs.google.com/presentation/d/1gww-KXR9VB8ujCGBGKSP4fgfyl-cqKww1-1b5PyxxN0/edit#slide=id.g195117afa8d_17_53).

## Lerna/Yarn
[Yarn](https://yarnpkg.com/getting-started) is actually a package manager, but we use it for building packages. Since the repository is a mono-repo, we use [lerna](https://lerna.js.org/) which makes it possible to execute yarn commands in subpackages (each subpackage has its own package.json file).

The most useful commands are:

```
yarn start # this commands starts and opens the storybook locally
yarn test # this command runs all the tests using jest
yarn lint/format # this command runs the linter/formatter
```

## Storybook
The storybook is the test environment for the editor which can be run locally using yarn start. For each plugin, an editing and a rendering view is displayed. Changes in the code or functionality of plugins can be thus tested using the storybook. There are no automated tests in the repository. 

## Serlo infrastructure
Within the Serlo infrastructure, the editor is embedded in the frontend. To learn more about the Serlo infrastructure, have a look at this [documentation](https://github.com/serlo/documentation/wiki/Serlo-Infrastructure). 

## Redux-devtools
```Redux-devtools``` is a tool that allows developers to trace all the actions dispatched to the store, inspect the payload, undo and redo the actions to get a better understanding of the redux process. To set it up, replace composeEnhancers [here](https://github.com/edtr-io/edtr-io/blob/5a79f3df760418b64ba31a3c413eb802be1fe033/packages/public/store-devtools/src/index.ts#L15) by

```typescript 
window.__REDUX_DEVTOOLS_EXTENSION_COMPOSE__ || compose
```

Additionally, switch the trace function on to select an action in the history and see the callstack that triggered it: 

```typescript
window.__REDUX_DEVTOOLS_EXTENSION_COMPOSE__({
     trace: true,
     traceLimit: 25,
   }) || compose
```

Furthermore, install the browser extension (for [Firefox](https://addons.mozilla.org/en-US/firefox/addon/reduxdevtools/)).
When you then open the storybook using yarn start, you can open the Redux Devtools panel by right-clicking and selecting ```Redux Devtools -> Open in a panel```. Now any change you make in the storybook will be traced in the panel.
