### Project deployment in Heroku
```
$ heroku login
```

#### Create a new Git repository
Initialize a git repository in a new or existing directory
```
$ cd my-project/
$ git init
$ heroku git:remote -a project-123
```
#### Deploy your application
Commit your code to the repository and deploy it to Heroku using Git.

```
$ git add .
$ git commit -am "make it better"
$ git push heroku master
```
#### Existing Git repository
For existing repositories, simply add the heroku remote
```
$ heroku git:remote -a project-123
```

## Deploying Node Server React Front End
https://daveceddia.com/deploy-react-express-app-heroku/

Simple setup demo per blog
```
$ mkdir rando; cd rando
$ yarn init -y
$ yarn add express password-generator

Heroku
$ git init
$ echo node_modules > .gitignore
$ git add .
$ git commit -m "Initial commit"
$ heroku create
$ git push heroku master 

<your url>/api/passwords

Create React App
$ yarn global add create-react-app
$ create-react-app client
add a “proxy” key in package.json like this:
"proxy": "http://localhost:5000"

Server scripts for postbuild:
"scripts": {
  "start": "node index.js",
  "heroku-postbuild": "cd client && yarn && yarn run build"
}

Deploy:
$ git add .
$ git commit -m "Ready for awesome"

$ git push heroku master

```

For Keepbook, the application uses Apollo Websockets, in order for the Client to connect to the Server, the end for localhost needs to be updated to the Heroku app name:
```
const GRAPHQL_ENDPOINT = `ws://localhost:${port}`;
const GRAPHQL_ENDPOINT = `wss://keepbook-123.herokuapp.com`;
```

Once deployed, the Login function will allow users to login in and sign up. However, React routing will not work. The server/index.js needs the below update for routing to work. 

```
if (process.env.NODE_ENV === 'production') {
	server.use(express.static('client/build'));
}

server.get('*', (request, response) => {
	response.sendFile(path.join(__dirname, 'client/build', 'index.html'));
});
```

