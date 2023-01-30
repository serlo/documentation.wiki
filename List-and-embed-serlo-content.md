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
(unfortunately, the playground is currently down)
```

With the id, you can embed the content within an iframe:

```html
<iframe src="https://de.serlo.org/1553?contentOnly"></iframe>
```

![grafik](https://user-images.githubusercontent.com/13507950/215427055-7e2a4bc1-08a9-4173-9e94-56f5ef9b9104.png)

The embedding will remove header, footer and sidebars and will focus on the content only.

You have to fix the width and height of the content. If you want to resize the content dynamically, we support iframe-resizer, https://github.com/serlo/athene2/wiki/Content-API#content-height gives an example how to use it.

Links are all opened in new tabs. Due to security limitations, the iframe can't navigate the parent frame directly.