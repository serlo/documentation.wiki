# How can I embed Serlo content?

Given the the id of the Serlo content (which is always the number in the URL of the content), you can embed the content within an [iframe](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/iframe):

```html
<iframe src="https://de.serlo.org/1553?contentOnly"></iframe>
```

The embedding will remove header, footer and sidebars and will focus on the content only:

![grafik](https://user-images.githubusercontent.com/13507950/215427055-7e2a4bc1-08a9-4173-9e94-56f5ef9b9104.png)

Basically you just need to append the parameter `?contentOnly` to the URL `https://serlo.org/[ID]`.

## How can I resize the iframe that it fits the width and height of the content?

You have to fix the width and height of the content. If you want to resize the content dynamically, we support [`iframe-resizer`](https://www.npmjs.com/package/iframe-resizer). Here is a basic example of how to use it:

```html
<script
  src="https://cdnjs.cloudflare.com/ajax/libs/iframe-resizer/4.3.2/iframeResizer.min.js"
  integrity="sha512-dnvR4Aebv5bAtJxDunq3eE8puKAJrY9GBJYl9GC6lTOEC76s1dbDfJFcL9GyzpaDW4vlI/UjR8sKbc1j6Ynx6w=="
  crossorigin="anonymous" referrerpolicy="no-referrer"></script>

<iframe src="https://de.serlo.org/1553?contentOnly"></iframe>

<script>
  iFrameResize({ log: true }, 'iframe')
</script>
```

You can also include npm package `iframe-resizer` directly in your application (see the documentation of the package on the [respective page]](https://www.npmjs.com/package/iframe-resizer)). Links in the `iframe` are all opened in a new tab (due to security limitations).

# List content

You use our GraphQL-API to fetch relevant data from our server. Visit the [graphql playground](https://api.serlo.org/___graphql) to try it out. There is an embedded documentation for the schema, here is an example how you can list all entities within a specific taxonomy term:

```qgl
{
  uuid(id:134206) {
    id
    ... on TaxonomyTerm {
      children {
        nodes {
          id
          __typename
          title
        }
      }
    }
  }
}
```

The result looks like this:

```json
{
  "data": {
    "uuid": {
      "id": 134206,
      "children": {
        "nodes": [
          {
            "id": 126369,
            "__typename": "Article",
            "title": "Auditiver Lerntyp"
          },
          {
            "id": 126373,
            "__typename": "Article",
            "title": "Kommunikativer Lerntyp"
          },
          {
            "id": 134811,
            "__typename": "Article",
            "title": "Was ist die Methodenkiste?"
          },
          {
            "id": 134638,
            "__typename": "Article",
            "title": "Was ist die Methodenkiste?"
          },
          {
            "id": 136257,
            "__typename": "Article",
            "title": "Mindmap "
          },
          {
            "id": 136677,
            "__typename": "Article",
            "title": "Möglichkeit durch das Programm \"Microsoft Power Point\""
          },
          {
            "id": 134952,
            "__typename": "Article",
            "title": "Motivierter im Sport"
          },
          {
            "id": 179565,
            "__typename": "Course",
            "title": "179565"
          },
          {
            "id": 179566,
            "__typename": "Course",
            "title": "Wissenschaftliches Denken"
          },
          {
            "id": 179704,
            "__typename": "Course",
            "title": "179704"
          }
        ]
      }
    }
  }
}
```