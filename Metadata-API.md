This Wiki page is Work In Progress! 

# Metadata Format

We use the specification [Allgemeines Metadatenprofil für Bildungsressourcen (AMB)](https://github.com/dini-ag-kim/amb) to describe our learning resources. It uses [JSON-LD](https://json-ld.org/) as a format with [schema.org](https://schema.org/) as the main vocabulary. For example, the metadata for the article ["Addition"](https://de.serlo.org/mathe/1495/addition) could look like the following:

```JSON
"@context": [
  "https://w3id.org/kim/lrmi-profile/draft/context.jsonld",
  {
    "@language": "de",
    "@vocab": "http://schema.org/",
    "type": "@type",
    "id": "@id"
  }
],
"id": "https://serlo.org/1495",
"type": [ "LearningResource", "Article" ],
"creator": [
  {
    "id": "https://serlo.org/324",
    "name": "122d486a",
    "type": "Person",
    "affiliation": {
      "id": "https://serlo.org/#organization",
      "type": "Organization",
      "name": "Serlo Education e.V.",
    }
  },
  {
    "id": "https://serlo.org/15491",
    "name": "125f4a84",
    "type": "Person",
    "affiliation": {
      "id": "https://serlo.org/#organization",
      "type": "Organization",
      "name": "Serlo Education e.V.",
    }
  },
  {
    "id": "https://serlo.org/22573",
    "name": "12600e93",
    "type": "Person",
    "affiliation": {
      "id": "https://serlo.org/#organization",
      "type": "Organization",
      "name": "Serlo Education e.V.",
    }
  },
  {
    "id": "https://serlo.org/1",
    "name": "admin",
    "type": "Person",
    "affiliation": {
      "id": "https://serlo.org/#organization",
      "type": "Organization",
      "name": "Serlo Education e.V.",
    }
  },
  {
    "id": "https://serlo.org/6",
    "name": "12297c72",
    "type": "Person",
    "affiliation": {
      "id": "https://serlo.org/#organization",
      "type": "Organization",
      "name": "Serlo Education e.V.",
    }
  },
  {
    "id": "https://serlo.org/677",
    "name": "124902c9",
    "type": "Person",
    "affiliation": {
      "id": "https://serlo.org/#organization",
      "type": "Organization",
      "name": "Serlo Education e.V.",
    }
  },
  {
    "id": "https://serlo.org/15473",
    "name": "125f3e12",
    "type": "Person",
    "affiliation": {
      "id": "https://serlo.org/#organization",
      "type": "Organization",
      "name": "Serlo Education e.V.",
    }
  },
  {
    "id": "https://serlo.org/15478",
    "name": "125f467c",
    "type": "Person",
    "affiliation": {
      "id": "https://serlo.org/#organization",
      "type": "Organization",
      "name": "Serlo Education e.V.",
    }
  },

  {
    "id": "https://serlo.org/27689",
    "name": "1268a3e2",
    "type": "Person",
    "affiliation": {
      "id": "https://serlo.org/#organization",
      "type": "Organization",
      "name": "Serlo Education e.V.",
    }
  },
],
"dateCreated": "2014-03-01T20:36:44+00:00",
"dateModified": "2014-10-31T15:56:50+00:00",
"headline": "Addition",
"identifier": {
  "type": "PropertyValue",
  "propertyID": "UUID",
  "value": 1495
},
"isAccessibleForFree": true,
"isFamilyFriendly": true,
"inLanguage": [ "de" ],
"interactivityType": { "id": "http://purl.org/dcx/lrmi-vocabs/interactivityType/active" },
"learningResourceType": [
  { "id": "http://w3id.org/openeduhub/vocabs/learningResourceType/text" },
  { "id": "http://w3id.org/openeduhub/vocabs/learningResourceType/worksheet" },
  { "id": "http://w3id.org/openeduhub/vocabs/learningResourceType/course" },
  { "id": "http://w3id.org/openeduhub/vocabs/learningResourceType/web_page" },
  { "id": "http://w3id.org/openeduhub/vocabs/learningResourceType/wiki" },
],
"license": { "id": "https://creativecommons.org/licenses/by-sa/4.0/" },
"mainEntityOfPage": {
  "id": "https://serlo.org/metadata-api",
  "provider": {
     "id": "https://serlo.org/#organization",
     "type": "Organization",
     "name": "Serlo Education e.V."
  },
},
"maintainer": {
  "id": "https://serlo.org/#organization",
  "type": "Organization",
  "name": "Serlo Education e.V.",
},
"name": "Addition",
"isPartOf": [
  { "id": "https://serlo.org/1292" },
  { "id": "https://serlo.org/16072" },
  { "id": "https://serlo.org/16174" },
  { "id": "https://serlo.org/33119" },
  { "id": "https://serlo.org/34743" },
  { "id": "https://serlo.org/34744" },
],
"publisher": [
  {
    "id": "https://serlo.org/#organization",
    "type": "Organization",
    "name": "Serlo Education e.V.",
  }
],
"version": "https://serlo.org/32614"
```