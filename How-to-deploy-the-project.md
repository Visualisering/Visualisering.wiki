### Server

Install dependencies
```shell
$ npm install
```

Run the app with: 
```shell
$ npm start
```
For a more permanent deployment something like [forever](https://www.npmjs.com/package/forever) or even better [deploying the node app as an upstart service](https://gist.github.com/learncodeacademy/3a96aa1226c769adba39) might be a good idea. 

### Client

- Change the server address constant - `WS_URL` - inside `/src/constants.js` to match your deployed server.

- Install dependencies
```shell
$ npm install
```

- Build production
```shell
$ npm run build:production
```

- Let a server host the minified, static files located inside `/build`. One easy way is to use github-pages.