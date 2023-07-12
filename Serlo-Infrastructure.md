## Our Infrastructure
We have a microservice architecture that looks like this:

<img width="801" alt="Bildschirmfoto 2021-03-03 um 15 05 51" src="https://user-images.githubusercontent.com/69151407/109817440-3b4c5780-7c32-11eb-94c5-60ed11684488.png">

We made this switch for a plethora of reasons:
* the monolith grew large and unwieldy
* with microservice infrastructure it is much easier to incorporate a new microservice that is suited to a specific problem without refactoring the entire code base (an example: it was no problem to insert a new database layer in Rust)
* in theory, integrating and working together with other learning software will be easier to do in the future
* serlo.org was not fast enough for our needs any longer

The switch has not been made completely yet, so serlo.org is still sticking around for now. Currently, the Cloudfare worker decides which request is routed via serlo.org and which is going through the api. However, we are working on eliminating serlo.org as soon as possible.

## List of repositories belonging to this project

* [`frontend`](https://github.com/serlo/frontend)
* [`api.serlo.org`](https://github.com/serlo/api.serlo.org)
* [`cloudflare-worker`](https://github.com/serlo/cloudflare-worker)
* [`database-layer`](https://github.com/serlo/database-layer)

## How we publish our services? Where can I find a changelog?

### `frontend` / `cloudflare-worker`

Both the `frontend` as well as the `cloudflare-worker` are published continuously. This means that always the most recent version on GitHub for each repository is also deployed in our infrastructure. Particularly:

* `frontend`: The current version of the [`staging` branch](https://github.com/serlo/frontend) is deployed in our staging environment at https://serlo-staging.dev/. The current version of the [`production` branch](https://github.com/serlo/frontend/tree/production) is deployed on our production environment at https://serlo.org. At https://github.com/serlo/frontend/compare/production...staging you can see the differences between both branches.
* `cloudflare-worker`: The current version of the [`main` branch](https://github.com/serlo/cloudflare-worker) is in general deployed in our staging and in our production environment. In case we need a different version for our staging environment in order to test features we create a temporary branch for it.

Thus both repositories do not have a changelog. The list of merged [pull requests](https://en.wikipedia.org/wiki/Distributed_version_control#Pull_requests) already reflect the list of last changes. For the repositories you can find them at:

* `frontend`:
  * [Last changes to the `staging` environment](https://github.com/serlo/frontend/pulls?q=is%3Apr+is%3Aclosed+base%3Astaging+is%3Amerged)
  * [Last changes to the `production` environment](https://github.com/serlo/frontend/pulls?q=is%3Apr+is%3Aclosed+base%3Aproduction+is%3Amerged) (Note that each PR in general already contain a short description of the main changes)
* [Last changes to the `cloudflare-worker`](https://github.com/serlo/cloudflare-worker/pulls?q=is%3Apr+is%3Aclosed+is%3Amerged)

### `api.serlo.org` / `database-layer`

For our backend micro services we use [semantic versioning](https://semver.org/). Both repositories contain a changelog for each version:

* [Changelog of `api.serlo.org`](https://github.com/serlo/api.serlo.org/blob/main/CHANGELOG.md)
* [Changelog of `database-layer`](https://github.com/serlo/database-layer/blob/main/CHANGELOG.md)

In order to check which version is currently deployed you can have a look at the following files (`server` stands for `api.serlo.org`):

* [Current version in the staging environment](https://github.com/serlo/infrastructure-env-staging/blob/main/api.tf#L4-L5)
* [Current version in the production environment](https://github.com/serlo/infrastructure-env-production/blob/main/api.tf#L4-L5)

## Legacy Infrastructure (not used any more)
Formerly, all requests would go through a monolith written in php (repo [`serlo.org-legacy`](https://github.com/serlo/serlo.org-legacy)). The path of a request would look like this:

<img width="554" alt="Bildschirmfoto 2021-03-03 um 15 06 08" src="https://user-images.githubusercontent.com/69151407/109817284-0cce7c80-7c32-11eb-8df3-e6961c34b74f.png">

## Overview of repositories

We have many repositories in our organization. They serve different purposes:

* [Repositories for a service on our infrastructure (tagged with `service`)](https://github.com/orgs/serlo/repositories?q=topic%3Aservice+archived%3Afalse&type=all&language=&sort=)
* [Repositories for setting up our infrastructure (tagged with `infrastructure`)](https://github.com/orgs/serlo/repositories?q=topic%3Ainfrastructure+archived%3Afalse&type=all&language=&sort=)
* [Repositories for evaluation / data-analysis (tagged with `data-analysis`)](https://github.com/orgs/serlo/repositories?q=topic%3Adata-analysis+archived%3Afalse&type=all&language=&sort=)
* [Repositories for project management (tagged with `project-management`)](https://github.com/orgs/serlo/repositories?q=topic%3Aproject-management+archived%3Afalse&type=all&language=&sort=)
* [Repositories for documentation (tagged with `documentation`)](https://github.com/orgs/serlo/repositories?q=topic%3Adocumentation+archived%3Afalse&type=all&language=&sort=)
* [Repositories with proof of concepts / prototypes / concepts (tagged with `poc`)](https://github.com/orgs/serlo/repositories?q=topic%3Apoc+archived%3Afalse&type=all&language=&sort=) 
* [Repositories with tools for development (tagged with `developer-tools`)](https://github.com/orgs/serlo/repositories?q=topic%3Adeveloper-tools+archived%3Afalse&type=all&language=&sort=)