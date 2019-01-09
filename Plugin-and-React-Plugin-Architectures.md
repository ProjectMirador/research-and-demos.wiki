I thought it might be useful to have a place to collect JavaScript plugin architectures, specifically with React and libraries in mind.

## Mapstore 2
Interesting application that has a React/Redux front end. See https://github.com/geosolutions-it/MapStore2/tree/master/web/client

They have some documentation on how plugins might work within their application: https://geosolutions-it.github.io/MapStore2/developer-guide/plugins-architecture.html

## Dynamically rendering components based on a store
Outlined approach in this blog post: https://www.nylas.com/blog/react-plugins/ a bit dated and uses flux, but I think the general principle may hold. (See implementation two below)

## Another dynamically rendering components based on a store
https://medium.com/@mike_mccready/creating-an-extensible-react-application-rendering-dynamic-plugins-bdd39b3b716c

## Nylas Mail - mail app that uses React 
This codebase https://github.com/nylas/nylas-mail/tree/master/packages/client-app seems like a well documented artifact of a React application that implements themes and plugins. The documentation here: https://nylas.github.io/nylas-mail/ is worth a read on various concepts that are similar to what we are doing.

## Draft JS
React based extensible text editor by Facebook https://github.com/facebook/draft-js . There is an additional GitHub org just about plugins: https://github.com/draft-js-plugins/draft-js-plugins

https://medium.com/@dschnr/better-reusable-react-components-with-the-overrides-pattern-9eca2339f646

