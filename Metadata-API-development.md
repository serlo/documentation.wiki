# Introduction
The Serlo Metadata API, described for users at [this page](https://github.com/serlo/documentation/wiki/Metadata-API) allows downloading the metadata of Serlo content.
It is mainly used by content aggregators like
* WirLernenOnline.de
* Bildungsserver.de
* edutags.de
* NBP Datenraum (not yet publicly accessible?)

that we want to support via our Metadata API so that teachers and students can find Serlo content on those pages.

The type of content returned by the Metadata API currently [includes applets, articles, courses, text exercises and exercise groups as well as video](https://github.com/serlo/database-layer/blob/dbe6942d3067e6e19c1e0d71cbdb4af1a319583c/server/src/metadata.rs#L212C1-L213C70).

# Format
The metadata is provided in a standardized format called [Allgemeines Metadatenprofil für Bildungsressourcen (AMB)](https://dini-ag-kim.github.io/amb/latest/) which translates to "general metadata profile for educational resources". Serlo is also involved in the AMB standard committee.

The AMB standard uses vocabulary from the [Schema.org](https://schema.org/) standard with JavaSript Object Notation Linked Data (JSON-LD) encoding. You can learn more about JSON-LD [here](https://json-ld.org/learn.html).

# Source
The core logic of the implementation is in [https://github.com/serlo/api.serlo.org/blob/staging/packages/server/src/schema/metadata/resolvers.ts](https://github.com/serlo/api.serlo.org/blob/staging/packages/server/src/schema/metadata/resolvers.ts) with tests in [https://github.com/serlo/api.serlo.org/blob/staging/__tests__/schema/metadata.ts](https://github.com/serlo/api.serlo.org/blob/staging/__tests__/schema/metadata.ts).

The SQL query has a [recursive part](https://github.com/serlo/api.serlo.org/blob/4595d2763d13149bc5c87486e49e665df3a0000c/packages/server/src/schema/metadata/resolvers.ts#L95-L118) for two reasons. The first is to get the layer of taxonomy containing the subject, so we can map the Serlo subject to the right subject category given by the AMB standard. The second reason for the recursive query is that we want to exclude certain parts of Serlo in the metadata that are not useful to students. Examples for the things we want excluded are sandboxes, content not finished yet or the community area.

We [currently have only images](https://github.com/serlo/frontend/tree/staging/apps/web/public/_assets/img/meta) that we can return links to as thumbnail for 5 subjects and in German. For the others we display the default Serlo logo. This could be extended in the future.

# Testing
To test your local changes to the Metadata API, you do not have to go through the Serlo API gateway. You can can send requests directly to the database-layer as described in the [Readme](https://github.com/serlo/database-layer/tree/main?tab=readme-ov-file#test-endpoints-with-yarn-fetch) like `./scripts/fetch.sh EntitiesMetadataQuery '{ "first": 100}'`. Check [here](https://github.com/serlo/database-layer/blob/dbe6942d3067e6e19c1e0d71cbdb4af1a319583c/server/src/metadata.rs#L39-L44) for additional optional arguments. Note that what is written in snake_case in the Rust file, has to be written camelCase in the JSON for the query.