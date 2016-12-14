## Welcome!

The aim of this wiki is to collate all the Tapestry discussions we usually have on Slack into a single reference-able place. It will cover the Tapestry code-base, what's already been written and agreed upon, any road-blocks and cool #fewtch features we want to add, as well as how it's consumed within a parent application and any cross-over points in-between. Hopefully we'll arrive at an agreed MVP that we can plan and organise within Trello.

### Tapestry
Tapestry should provide a simple way to create a Wordpress API led, React rendered website. It should handle booting the server, bundling the client, routing, production builds, deployment, styling etc. The parent application should only need to pass a Wordpress URL and a set of top-level components that match Wordpress's default data-types, a post, page and category.

It should allow us to create a site with a folder structure similar to this:
```
website/
  components/
    base.js
    category.js
    page.js
    post.js
  package.json
  tapestry.config.js
```
With each top-level component consuming props directly from the API, `props` in this case will be the exact `json` data returned from an API call.
```js
import React from 'react'

const Component = (props) =>
  <h1>{props.title.rendered}</h1>

export default Component
```
Who knows what `tapestry.config.js` will eventually turn out like, but for now it exports an object referencing the top-level components and site url.
```js
import Base from './components/base'
import Category from './components/category'
import Page from './components/page'
import Post from './components/post'

export default {
  components: { Base, Post, Page, Category },
  url: 'foundry.press'
}
```