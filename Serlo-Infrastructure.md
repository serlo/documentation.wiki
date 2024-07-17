## Our Infrastructure
We have a microservice architecture that looks like this (note: this pic is outdated):

<img width="801" alt="Bildschirmfoto 2021-03-03 um 15 05 51" src="https://user-images.githubusercontent.com/69151407/109817440-3b4c5780-7c32-11eb-94c5-60ed11684488.png">

We made this switch for a plethora of reasons:
* the monolith grew large and unwieldy
* with microservice infrastructure it is much easier to incorporate a new microservice that is suited to a specific problem without refactoring the entire code base (an example: it was no problem to insert a new database layer in Rust)
* in theory, integrating and working together with other learning software will be easier to do in the future
* serlo.org was not fast enough for our needs any longer

## List of most important repositories

* [`frontend`](https://github.com/serlo/frontend)
* [`api.serlo.org`](https://github.com/serlo/api.serlo.org)
* [`cloudflare-worker`](https://github.com/serlo/cloudflare-worker)

