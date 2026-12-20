AnonymousOverflow is a frontend for StackOverflow and other Stack Exchange sites. Instead of your browser contacting StackOverflow (which collects IP addresses, browser fingerprints and browsing data, and serves ads and trackers), the server fetches the question pages, strips the clutter, and serves back minimal static HTML.

### Features

- Any Stack Exchange site via a path prefix: `/exchange/<site>` (for example `/exchange/serverfault/questions/12345/some-title`)
- Pages usable without JavaScript on the client side
- Images proxied through the server so that no request goes to StackOverflow image hosts from your browser
- Syntax highlighting and math rendering handled by locally served assets
