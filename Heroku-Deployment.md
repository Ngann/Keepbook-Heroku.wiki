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

*Side note since this project is has a server and a client, we may need two Heroku Apps, one for the client and one for the server. How true this is, we're still looking into it.
