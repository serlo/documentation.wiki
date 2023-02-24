# The content format of the Serlo editor

## The basic idea behind the plugin system

Let's consider the
following [article about the difference quotient](https://de.serlo.org/community/234893/differenzenquotient-nur-hauptinhalt)
as an example:

![example of an educational content](https://raw.githubusercontent.com/serlo/documentation/main/images/main-content-with-border.png)

The content can be separated in a list of logical sub-elements like "text", "equation" or "GeoGebra applet" in the above
example. More elements like "multiple choice exercise", "video" or "definition" can be considered. We call these logical
elements of a content "plugins". A plugin is described in JSON in the form:

```json5
{
  "plugin": "...", // name of the plugin
  "state": ... // necessary information to describe the plugin
}
```

Each plugin defines the form of its state. For example, for rendering an externally hosted GeoGebra applet we only need its ID on `geogebra.org` and thus
only a `string`. In the above example we have
the [GeoGebra applet with ID `nnrmthf4`](https://www.geogebra.org/material/iframe/id/nnrmthf4) and thus we describe the
applet integration via the JSON:

```json
{
  "plugin": "geogebra",
  "state": "nnrmthf4"
}
```

In this form we can describe the whole content and thereby get a list of plugins. We unite this list in a so
called `rows` plugin. The `rows` plugin describes semantically an arbitrary list of plugins from a list of possible
plugin types. So we end up with the following JSON:

![content with plugin system](https://raw.githubusercontent.com/serlo/documentation/main/images/main-content.png)

This content format can be used to describe arbitrary educational content. When a new content format is needed (like a
certain type of interactive exercise) we can define a plugin type. In this way the content format of Serlo is easily
extendable.

## Template plugins

Plugins can be also used to structure content. An example is our `article` plugin for [serlo.org](https://serlo.org). We learned that a
good article at our website follows a certain structure: There is often a short introduction in the beginning, possibly
with a picture illustrating the topic. Afterwards, there is the main content which is followed by exercises and links to
related content. Since we wanted to help our authors to create high quality content, we introduced the `article`
plugin a couple of months ago. It follows the basic structure we identified to be useful (in the editing mode all
elements besides the main content are optional):

![the basic structure of the article plugin](https://raw.githubusercontent.com/serlo/documentation/main/images/article-template.png)

You can use template plugins to standardize your own content formats or learning scenarios and guide your authors accordingly.

## Combining template and content plugins

We can combine the power of template plugins with the list of available content plugins. In the following you see content format for the
article ["Differenzenquotient"](https://de.serlo.org/community/234583/differenzenquotient):

![source code for article "Differenzenquotient"](https://raw.githubusercontent.com/serlo/documentation/main/images/article-example.png)

## Storing and editing Metadata

Metadata about a plugin - like the `license` and the description `meta_description` of an article - is also stored
inside the `state` object:

```json
{
  "plugin": "article",
  "state": {
    "id": 234583,
    "license": {
      "id": 1,
      "title": "Dieses Werk steht unter der freien Lizenz CC BY-SA 4.0.",
      "url": "https://creativecommons.org/licenses/by-sa/4.0/deed.de",
      "iconHref": "https://i.creativecommons.org/l/by-sa/4.0/88x31.png"
    },
    "title": "Differenzenquotient",
    "meta_title": "Differenzenquotient",
    "meta_description": "Der Differenzenquotient beschreibt..."
  }
}
```

## List of plugins
### List of already implemented plugins at serlo.org

The following plugins are already implemented (see
also [this list](https://github.com/serlo/serlo.org/blob/main/packages/private/edtr-io/src/plugins.tsx#L94-L390) in our
source code).

#### Standard elements

* `anchor` – an anchor which can be referenced in a link
```typescript
interface Anchor {
  plugin: "anchor",

  // Name of the anchor
  //
  // The anchor will be rendered as <div id="{plugin.state}"/>,
  // so that it can be referenced as http://serlo.org/xyz#{plugin.state}
  // in links
  state: string
}
```
* `box` – a semantic box like an example, a definition, a theorem, a hint, etc.

```typescript
interface Box {
  plugin: "box",

  // The box will be rendered as <figure id="{plugin.state.anchorId}">
  state: {
    // type of box: blank, example, citation, approach, etc.
    type: string,
    // optional title for the box 
    title: {
      plugin: "text",
      state: {}
    },
    // name of anchor so that the box can be referenced in links (see anchor)
    anchorId: string,
    // a box can contain text, code, equations, image, multimedia content or a table
    // any of the above is wrapped in a rows plugin
    content: {
      plugin: "rows",
      state: {}
    }
  }
}
```
* `equations`
```typescript
interface Equations {
  plugin: "equations",

  // The equations are rendered as <table/>
  state: {
    // The transformations are saved as steps where each step contains a left-hand side, a sign, a right-hand side, the transformation and a textual explanation (inline)
    steps: [
      { 
        left: string,
        sign: string,
        right: string,
        transform: string,
        explanation: {
          plugin: "text", 
          state: {}
      }
    ],
    // The first explanation is rendered above the equation sign of the first step
    firstExplanation: {
      plugin: "text",
      state: {}
    }
    transformationTarget: 'equation',
  }
}
```
* `highlight` - highlight of programming code
```typescript
interface Highlight {
  plugin: "highlight",
  
  // Highlight is rendered as a <textarea>
  state: {
    // The programming code
    code: string,
    // Choose a programming language
    language: string,
    // Option to show line numbers (similar to IDE)
    showLineNumbers: false,
  }
```

* `image` – an image
```typescript
interface Image {
  plugin: "image",

  // An image is rendered as <img src="{plugin.state.src}" alt="{plugin.state.alt?}">
  state: {
    // The url to the image's location 
    src: string,
    // The image can be a link
    link?: {
        // The url of the link
        href: string,
        // Option to open the link in a new tab
        openInNewTab: false
    },
    // alternative information for an image if image cannot be viewed
    alt?: string,
    // Optional setting of the maximal width of the image
    maxWidth?: number,
    // Optional caption that can be added to the image
    caption?: {
      plugin: 'text', 
      state: {}
    }
  }
} 
```
* `multimedia` – text with an illustration media object (like an image)
```typescript
interface Multimedia {
  plugin: "multimedia",
  state: {
    // The left-hand side of the multimedia object can contain text, a highlight, an anchor, equations, an image or a serloTable
    explanation: {
      plugin: "rows",
      state: {}
    },
    // The right-hand side can be either an image, a video or a geogebra applet
    multimedia: {
      plugin: "image",
      state: {}
    },
    illustrating: true,
    width: number
  },
}
```
* `rows` – an arbitrary list of plugins from a defined list of plugin types
```typescript 
interface Rows {
  plugin: "rows",
  
  // The rows plugin is rendered as a div with an tab index
  // The rows are a list of plugins from a predefined plugin registry
  state: [
    {
      plugin: "text", 
      state: {}
    }
  ]
}
```
* `separator` – a separator (e.g. `<hr/>` in HTML) 
```typescript 
interface Separator {
  plugin: "separator",
  state: undefined
}
```
* `spoiler` – a spoiler
```typescript
interface Spoiler {
  plugin: "spoiler",

  // The spoiler is a drop down that can be opened inside an article 
  state: {
    // title of the spoiler
    title: string, 
    // A spoiler contains rows of text or other content types
    content: {
      plugin: "rows",
      state: {}
    }
  }
}
```
* `serloTable` - a table with row and column headers
```typescript 
interface SerloTable {
  plugin: "serloTable",

  // The Serlo Table is structured into rows where each row contains a column list. Each row-column entry is a text content.
  state: {
    rows: [
      {
        columns: [
          {
            content: {
              plugin: "text",
              state: {}
            }
          }
        ]
      }
    ],
    // Specifies whether only column headers or only row headers or both are displayed
    tableType: string
  }
}
```
* `text` – a rich text element
```typescript
interface Text {
  plugin: "text",

  // We use SlateJS for rich-text editing
  state: SlateValue
}

type SlateValue =
  | Paragraph
  | OrderedList
  | UnorderedList
  | ListItem
  | ListItemText
  | Heading
  | Link
  | MathElementType

export interface Heading {
  type: 'h'
  level: 1 | 2 | 3
  children: CustomText[]
}

export interface Paragraph {
  type: 'p'
  children: CustomText[]
}

export interface Link {
  type: 'a'
  href: string
  children: CustomText[]
}

export interface UnorderedList {
  type: 'unordered-list'
  children: ListItem[]
}

export interface OrderedList {
  type: 'ordered-list'
  children: ListItem[]
}

export interface ListItem {
  type: 'list-item'
  children: ListItemText[]
}

export interface ListItemText {
  type: 'list-item-child'
  children: CustomText[]
}

interface CustomText {
  text: string
  strong?: true
  em?: true
  code?: true
  color?: number
}
```

* `video` – an included video
```typescript
interface Video {
  plugin: "video",
  state: {
    // The url to the video's location 
    src: string,
    // Alternative information for the video if the video cannot be viewed
    alt: string
  }
} 
```

#### Educational content plugins

* `geogebra` – an included GeoGebra applet
```typescript
interface Geogebra {
  plugin: "geogebra",

  // Id of the geogebra applet
  state: string
}
```
* `inputExercise` – an exercise with an input element
```typescript
interface InputExercise {
  plugin: "inputExercise",

  // The input exercise contains only the response part of the exercise (the task is a separate content)
  state: {
    // response type: either text, number or mathematical expression
    type: string, 
    // option to specifiy unit for answer (e.g. "kg")
    unit: string, 
    // multiple answers can be entered
    answers: [
      { 
        // the answer as a string
        value: string,
        // whether the given answer is correct
        isCorrect: boolean,
        // customizable text feedback for the user, e.g. "Well done!"
        feedback: {
          plugin: "text",
          state: {}
        }
      }
    ]
  }
}
```
* `scMcExercise` – single or multiple choice exercise
```typescript
interface ScMcExercise {
  plugin: "scMcExercise",

  // // The scmc exercise contains only the response part of the exercise (the task is a separate content)
  state: {
    // single or multiple choice
    isSingleChoice: false, 
    // multiple answers can be entered
    answers: [
      { 
        // each answer contains a text content
        content: {
          plugin: "text", 
          state: {}
        },
        // flag whether answer is correct or false
        isCorrect: false,
        // text feedback for the user
        feedback: {
          plugin: "text",
          state: {}
        }
      }
    ]
  }
} 
```
* `serloInjection` – another content of serlo.org which shall be included
```typescript
interface SerloInjection {
  plugin: "injection",

  // Id of the Serlo article that is injected
  state: string
} 
```
* `solution` – the solution of an exercise
```typescript
interface Solution {
  plugin: "solution",
  state: {
    // prerequisites specified for understanding the exercise
    prerequisite?: {
      // id of the referenced Serlo article
      id: string,
      // title of the referenced Serlo article
      title: string,
    },
    // solution strategy described textually 
    strategy: {
      plugin: "text",
      state: {}
    },
    // the solution is structured into different steps where each step can contain text, images or other content types
    steps: {
      plugin: "rows",
      state: {}
    }
  }
}
```
* `textExercise` – an exercise
```typescript
interface Exercise {
  plugin: "exercise",

  // The exercise plugin combines the task description and the responses
  state: {
    // The task
    content: {
      plugin: "rows",
      state: {}
    },
    // The responses, either of type scMcExercise or inputExercise
    interactive: {
      plugin: "scMcExercise",
      state: {}
    }
  }
}
```

#### Template Plugins

* `serloArticle` – a basic structure of an article for serlo.org
```typescript
interface Article {
  plugin: "article",

  // 
  state: {
    introduction: {
      plugin: "articleIntroduction", 
      state: {}
    },
    content: {
      plugin: "rows",
      state: {}
    },
    exercises: [
      { 
        plugin: "injection", 
        state: string
      }
    ],
    exerciseFolder: relatedContentItemState,
    relatedContent: {
      articles: []list(relatedContentItemState),
      courses: []list(relatedContentItemState),
      videos: []list(relatedContentItemState),
    }),
    sources: [
      {
        href: string,
        title: string,
      }
    ]
  ),
```
* `serloArticleIntroduction` – the introduction of an article
```typescript
interface SerloArticleIntroduction {
  plugin: "articleIntroduction",

  // The articleIntroduction is a special type of the multimedia plugin where the explanation is a text plugin and the multimedia content type is restricted to images
  state: {
    // The text on the left-hand side of the image
    explanation: {
      plugin: "text",
      state: {}
    }
    // The image to the right-hand side of the text
    multimedia: {
      plugin: "image",
      state: {}
    }
  }
}
```
### List of deprecated features
* `blockquote` – a citation
```typescript
interface Blockquote {
  plugin: "blockquote",

  // The blockquote is rendered as <blockquote/> and contains a text plugin
  state: {
    content: {
      plugin: "text", 
      state: {}
    }
  }
}
```
* `important` – a box with an important message
```typescript
interface Important {
  plugin: "important",

  // important is a rendered as a special box and contains the message as a text plugin
  state: {
    plugin: "text", 
    state: {}
  }
}
```
* `table` – a table
```typescript
interface Table {
  plugin: "table",
  // the markdown string
  state: string
}
```
### List of planned features

* "Fill the blanks" exercises
* "Drag and Drop" exercises
* "Image hotspot" exercises

