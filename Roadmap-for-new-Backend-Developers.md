If you are new at serlo and want to contribute in the backend, we recommend you to start with the following steps.

1. First of all, you have to understand the product.  
1.1. Read about [Serlo in Wikipedia](https://de.wikipedia.org/wiki/Serlo) (if you don't understand German, make your browser translate the page).  
1.2. Visit [serlo.org](https://serlo.org) (if you want to go the English platform, click [here](https:/en.serlo.org)).  
1.2.1. See some articles, courses, exercises... (the so called `entities`)  
1.2.2. See how the content is structured (v.g. _Mathematics_ > _Geometry_ > _Sine, Cosine and Tangent_). These are the so called `taxonomy terms`.  
1.2.3. See comments at [serlo.org/discussions](https://serlo.org/discussions).  
1.3. Make an account, try to edit some content you know about (v.g. at informatics) or simply try it out in our [sandbox](https://de.serlo.org/community/106082/testbereich).  
1.4. Ask for info on how to login in staging, log in as one active user, go to [serlo.org/notifications](https://serlo.org/user/notifications). These are the `events`.  

2. As backend developer you are going to work mainly in our [API](https://github.com/serlo/api.serlo.org) and [Database Layer](https://github.com/serlo/database-layer). Besides that, cloudflare worker (see below).  
2.1. Make sure you are confortable developing with Rust and Typescript. Take a look at our [wiki about learning resources](https://github.com/serlo/documentation/wiki/Resources-for-new-Programmers).  
2.1.1. Setup your development enviroment for Rust and Typescript. Take a look at [Setup toolchain](https://github.com/serlo/documentation/wiki/Setup-toolchain), if you need help.  
2.2. Take an issue for a new operation/endpoint, if there is any. Start with the [database layer](https://github.com/serlo/database-layer). Read our wikis about the [database structure](https://github.com/serlo/documentation/wiki/Database-Explained) and the [DB layer itself](https://github.com/serlo/documentation/wiki/Database-Layer).  
2.3. When ready with DB layer, go to [the API](https://github.com/serlo/api.serlo.org), now you should have a basic understanding of GraphQL.  
2.4. Read our [wikis regarding API](https://github.com/serlo/documentation/wiki/Introduction-to-api.serlo.org)

3. [Cloudflare worker](https://github.com/serlo/cloudflare-worker) is our important reverse proxy to communicate with our backend services.  
3.1. Take a look at the repo and get a basic understanding of what it does.  

4. Other services are also important part of the backend stack, particularly Ory Kratos for user management.  
4.1. Clone [serlo/local-dev-env](https://github.com/serlo/local-dev-env) and see other relevant services (kratos, rocket chat, hydra...). Take a look at their docs.  
4.2. We're constantly developing new micro-services, see our active repos for some of them.  