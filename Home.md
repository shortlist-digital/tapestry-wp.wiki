## Welcome!

The aim of this wiki is to collate all the Tapestry discussions we usually have on Slack into a single reference-able place. It will cover the Tapestry code-base, what's already been written and agreed upon, any road-blocks and cool #fewtch features we want to add, as well as how it's consumed within a parent application and any cross-over points in-between. Hopefully we'll arrive at an agreed MVP that we can plan and organise within Trello.

### Tapestry
Tapestry should provide a simple way to create a WP-API led, React rendered website. It should handle booting the server, bundling the client, routing, production builds, deployment etc. The parent application should pass a Wordpress URL and a set of top-level components that match Wordpress's default data-types, a post, page and category.

It should allow us to create a site with a folder structure similar to this:
```
website/
  components/
  package.json
  tapestry.config.js
```