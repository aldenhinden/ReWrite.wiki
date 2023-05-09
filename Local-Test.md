# Welcome to the ReWrite wiki!

## How to test locally
Install needed dependencies by going to the specific directory and then run "npm install"
- For front end, go to /src/ui/ then run "npm install"
- For back end, go to /src/backend/ then run "npm install"

### Front End
Start server by going to /src/ui/ then run "ng serve --open"
- This will start the server then open it in a new tab at localhost:4200
- Tested Angular version is 15.2.6

### Back End
Start back end server by going to /src/backend/ then run "node server.js"
- This will start the back end server that will receive/send information to and from the client (website/front-end)

After starting both servers, you can interact with the website which will make calls towards the back end server that will then be relayed back to the front end.