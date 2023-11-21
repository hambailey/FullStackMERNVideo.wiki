<!-- language-all: lang-js -->

# Part 1 (Second Video Watched)

## Part 1

[MERN Stack Full Tutorial | User authentication, JWT, Node.js, MongoDB, React and more](https://www.youtube.com/watch?v=Ejg7es3ba2k) (Youtube)

I worked my way through Part 2 of the tutorials and seem to be missing some work in initializing React, such as the login text fields displayed on the website in the video. They are not on my website. I will now work my way through the Part 1 of the series.

### Chapter Initialize React App

He says that we will be taking a look at every part of the application. He creates a file called server/index.js. We will start by setting up a simple React app since React can run stand alone. He executes in the root folder of the project (full-mern-stack-video)

> Test

```
npx create-react-app client
```

(I am not doing this since I did this at the beginning of watching the other video.) This initializes the react server locally under '~/full-mern-stack-video/client' since I ran the command from the 'full-mern-stack-video' directory. I'm not sure why some files were different causing my login text fields to not be created on my website, but they are created on his video. That is why I am working through Part 1.

index.js:

```
// MERN = Mongo + Express + React + NodeJS (You have to be using NodeJS if you are using Express, so redundant.)
// Development = NodeJS server + React server
// Production = NodeJS server + static react files
```

### Chapter Initialize Node App

First step is to initialize the project. In the 'server' directory, execute `yarn init`

```
yarn init
```

He navigates to the client folder and executes

```
yarn
```

...which I've done previously. This creates files in the directory. This starts a yarn project on port 3000 by default. When you are deploying this on production (on a real website/server), you will not have a react server running, because React is only html, css, and javascript. At the end of the day, React is just javascript. The reason you need a server is React needs a transpilation step. JSX visual aid, modern javascript syntax, needs a transpilation step. Sobeebell(?), webpack, all this stuff, is sitting in the server doing that as you type, the hot reloading stuff and without actually defishing(?) anything. All of that stuff happens. But the moment that happens, you see that on the screen, it refreshes in all the things. You don't necessarily need that on a production server. 

We have our React app up and ready on the server. We also want to have our server in place for the next step. We have covered React in MERN, now we need to: (I have not done this command in this project so I will navigate to the 'server' folder on the server and execute this command).

```
$ yarn init
```

"If you are using npm, you can just use <code>npm init</code>." He just keeps the default options. "You can also specify -y flag for <code>yarn init</code>. You can see we have a package.json file here." Here he links a video on 'How to install npm and node on windows/mac/linux.'!

I could have used that earlier. Maybe I would have worked on the Part 1 video first if it were a little more obvious that the Part 2 video actually was part 2 in a series. "Once you have done that, you will see it is very easy to setup a project."

"Next you will install Express. Express is a NodeJS framework which allows your application to have easier looking syntax. You can technically do all the things that are in Express, in NodeJS, but Express just makes it easy on the eyes."
```
$ yarn add express
```
Currently, <code>cat package.json lists dependencies -> express</code> is currently v4.18.2. Do I need to run this command? I'll do it anyway. 
```
$ cat package.json
saved 1 new dependency
v4.18.2
```
And the version is the same. "This will install the ExpressJS package inside the 'server' folder." Upon executing this command, you will see this listed in the 'package.json' dependencies. If we edit the HTML in 'App.js', it will now refresh the React server automatically to update the changes. Similarly, if we add nodemon, the server will automatically update settings so we don't have to manually manage the server for updates. Here we add:

```
$ yarn add nodemon
```

"Here we can see the React server running which will reflect the '~/full-mern-stack-video/client/src/App.js' contents on the webpage" (My server does not display since I did the second video first. I will push through and replicate the steps in this video to achieve the 'App.js' displaying on the webpage). 

His 'App.js' is way different from mine already.  What did I miss? Currently, his 'App.js' is:

```
import logo from './logo.svg'
import './App.css'

function App(){
	return{
		<div className="App">
			<header className="App-header">
				<img src={logo} className="App-logo" alt="logo" />
				<p>
					Edit <code>src/App.js</code> and save to reload!!! codedamn
				</p>
				<a
					className="App-link"
					href="https://reactjs.org/"
					target="_blank"
					rel="noopener noreferrer"
				>
					Learn React
				</a>
			</header>
		</div>
	);
}

export default App;
```

At this point, he adds a script to 'package.json': "dev": "nodemon index.js"

```
"license": "MIT",
	"scripts": {
		"dev": "nodemon index.js"
	},
```

This script executes <code>yarn nodemon index.js</code> from the command line when ever I execute <code>yarn dev</code> or <code>npx dev</code> or <code>npm run dev</code> on the command line. When we test <code>yarn dev</code>, it runs normal with a clean exit (mine doesn't and I'm assuming it has to do with having my server already setup remotely. I will not pursue fixing this issue.) Right now the, <code>yarn dev</code> just runs the node file and exits because there is one long running process on the server.

Once express is added, we will update 'index.js' to reflect:

```
// MERN = Mongo + Express + React + Node

// Development = Node.js server + React server

// MEN

// E - Express

const express = require('express')//This tells the program express is required to run.
const app = express()//Then need to call express as a function to initialize a new application.	 

//Then you can specify some route, here for instance:
//'hello' is the directory.
//And this accepts a request and a response option, which can be used to 
//datamine the headers the client has parsed or what you want to send to 
//client.
//In this case we will just say 'hello world'.
app.get('/hello', (req,res) => {
	res.send('hello world')
})
```

Then, once nodemon is added, the final thing required is to start the server, and we will listen to port 1337.

```
app.listen(1337, () => {
	consol.log('Server started on port 1337')
})
```

Let's try to see the changes we have made by putting the location in a browser address bar. He goes to `localhost:1337/hello` and sees 'hello world' on a white webpage with nothing else on it. Instead of `localhost:1337/hello`, I should be able to see it by replacing `localhost` with the IP address of the server: `138.197.112.125:1337/hello`. (This is still a blank webpage for me in the process, currently it is fixed)

Reminder, there is two servers running. The React server, which is a 'fake' | 'development environment' server on my local PC since it is not utilized in production. The second is the Node server | 'the production environment', which is the actual production server. But, for now, we are developing as if we have 2 different servers. In production, the 'hello world' server would be updated automatically once the development code is submitted to github. You can achieve that at this phase of the setup process but you would have to a lot of patching and lose a lot of features such as: hot reloading, etc.

Now, let's create a very simple app to handle login, registration, and setting up our favorite code to be displayed on a dashboard. At this point he deletes all the code inside 'App.js' -> return statement (the default React html server):

```
import { useState } from 'react'
import './App.css'

function App(){
	return(
		//We really want to carry this information as state variables.
		const [name, setName] = useState('')
		const [email, setEmail] = useState('')
		const [password, setPassword] = useState('')
		
		<div>
			//We are keeping the layout extremely simple and will let CSS control that later.
			<h1>Register</h1>
			<form>
				//ok now you can see I (bodid?) useState from here instead of a boiler plate template.
				<input 
					value={name}
					onChange={(e) => setName(e.target.value)}
					type="text"
					placeholder="Frist Name"
				/>
				<br />
				<input
					value={email}
					onChange={(e) => setEmail(e.target.value)}
					type="email"
					placeholder="Email"
				/>
				<br />
				<input
					value={password}
					onChange={(e) => setPassword(e.target.value)}
					type="password"
					placeholder="Password"
				/>
				<br />
				<input type="submit" value="Register" />
			</form>
		</div>
	)
}

export default App
```

The webpage now has a registration with 3 text fields and a submit button. Now it tries to redirect you to a new webpage and we will manage that by changing `<form>` to `<form onSubmit={registerUser}>`, and inserting after the constants (I fixed comments to work correctly in HTML here. Can't tell before since the webpage doesn't display):

We are going to have an `/api/register` route where we will pass the body as the following object: `JSON.stringify{name,email,password}`. This data will be sent to the backend. We also need to tell the backend we are sending it as a content type of `application/json`. This is necessary because there are a lot of content types (binary, UML, etc., ...). We will be waiting for the response of the fetch. After the `response`, we will also try to convert the data into a json format: `const data = await response.json()` and just add a `console.log(data)` on the end of the `registerUser()`.

This end the first part and leads us into requiring a link between the front end and back end. But, before we do that, we forgot to register the event. Update to:

```
		async function registerUser(event){
			event.preventDefault()
```

We need this for the form default behavior is to `onSubmit` the user data `{registerUser}` redirect to that particular page which we have specified as an action.

He gets error: 

> failed to execute 'fetch' on 'Window'.

So, he updates the code with the following:

```
			const response = await fetch('http://137.197.112.125:1337/api/register', {
				method: 'POST',
				headers: {
```

Now we get regular errors, which are fine:

> access to 'fetch' blocked by CORS...

We will fix this error now.

Setting up the CORS policy in `index.js`. We will add package `cors` through the command line on the remote server.

```
$ yarn add cors
"Saved 1 new dependency." Success.
```

What does `cors` do? Normally, the React registration webpage would resolve on the NodeJS webpage (server). So you probably don't need `cors` on production, but `cors` is required when you are developing because browsers require certain security measures and `cors` is one of them. (Seems like we don't have `cors` in the React server by default.) Once installed, we call it from the `index.js`:

```
const app = express()//Then need to call express as a function to initialize a new application.	 
const cors = require('cors')

app.use(cors())
```

We will just say that `cors` is a middleware. (and he types up the code `app.use(cors())`). Middleware is just a function that manipulates the response and in most cases, passes the response to the next function. It sets correct headers on the response to get Chrome to allow communication with cross origins. This is a cross origin because of the different routes: his `cors` error says

> "Access to the fetch at 'http://localhost:1337/apy/register' ... origin 'http://localhost:3000/'.

If they were all on the same port, it would not be cross origin.

Let us start our server again:

```
$ node build/regenerateAllCertificates.js
$ yarn dev
```

He uses this node command, but 'regenerate...' is not in my `build` folder, which as you'll know we changed the name of the `build` folder to `static` in the second video when we moved it into the `server` folder from the `client` folder. Now when you submit a user registration on the webpage, you should get an error:

> Uncaught (in promise) syntax error: Unexpected token < in JSON...

because we are receiving the wrong response.

Now it is time to setup a handler called `app.post` for `/api/register`. (app.get is overwritten) "We can just go ahead and say 'res.json({ status: 'ok' }) (inside app.post). But how do we get the body? (from what to what? please define!) Which they use it as <passive? password?> (I can't understand this guys accent and partial sentences sometimes). This `console.log(req.body)` returns undefined. We are receiving the body, but it is not available on the `request.body` syntax. This route (/api/register) does not know you are passing JSON. So, insert `app.use(express.json())`.

```
app.post('/api/register', (req,res) => {	
	console.log(req.body)
	res.json({ status: 'ok'})
})
app.use(cors())
app.use(express.json())
```

This line tells it to pass anything that comes as body to be in the format JSON, and populates the body so that body is not undefined (location of undefined? the route '/api/register'? nodejs server?).

We are basically done with Express and Node in the MEN stack. Now we need to link MongoDB. We will do that by installing package `mongoose`.

```
$ yarn add mongoose
Success Saved lockfile.

Success Saved 17 new dependencies"
```

"Mongoose allows us to define models and work with MongoDB. Mongoose is a (<oh-ah-dem>ohahtem?O ah dim?O.R.M.? O.R.dem?) which allows you to connect to MongoDB. But it can be used for data validation and schema validation. Create file `server/models/user.model.js` (you can call it user.js or what ever you want to do)'. (We already have this file since we imported files after Part 1 was completed.) 

1st thing you want to do is get mongoose: <code>const mongoose = require('mongoose')</code>.

And you want to define a model: <code>const User = new mongoose.Schema({})</code>.

It should have properties like: name, email, password, quote. And we want to say it belongs to a certain collection: `user-data`. This is the name of the collection in MongoDB. Next we assign the schema to a model: `const model = mongoose.model('UserData', User)`. `UserData` is the model's name in MongoDB. `User` is the name of the schema in MongoDB. 'const model' is the variable carrying the model. Finally, `module.exports = model`. "I probably should have done this in ESX but we may do that in the future."

```
const mongoose = require('mongoose')

const User = new mongoose.Schema(
	{
		name: { type: String, required: true },
		email: { type: String, required: true, unique: true },
		password: { type: String, required: true },
		quote: { type: String },
	},
	{ collection: 'user-data' }
)

const model = mongoose.model('UserData', User)

module.exports = model
```

We need to import mongoose in 'index.js'.

```
const cors = require('cors')
const mongoose = require('mongoose')
```

He keeps saying "import". Does `const <variable> = require(<packageName>)` import? or is it just a parallel phrasing for how to tell the program to not start unless the package is installed. Based on the way these constants are layed out, it is a literal for of importing.

```
const express = require('express')
const app = express()
...
app.use(express.json())
```

The express package is assigned to variable `express`. This variable is in turn assigned to variable `app`. Variable `app` is told to initiate a method over an element called `express` being told to initiate method `json()` (according to my java experience). 

We are importing mongoose because we want to connect to mongoose before anything happens to the server (like post?). The good thing about mongoose - even though `mongoose.connect('')` is a promise - mongoose internally queues - <Carlehleb?> queues things todo if the connection is not ready yet. You can technically connect it in a syncronous way (like inside the `app.post`) and start using it anyway you like. You want to specify a string inside the `mongoose.connect()` method - connection string. "In my case, I'm just running a localhost mongodb." He checks to see if mongodb is running by opening a floating 2 option docker menu and says "It is not running". He starts his docker here. "For you - you will have to start mongodb on your system. Again, it is pretty straight forward. `google > mongobd community download > install it > open it`. It will automatically be started on port 27017. Once that is done, you should be able to write something like 27017 and the name of the database. The good thing about mongodb is you can specify the database name and collection name in the code (in the `index.js` file?) and it will create it if not present. We are going to save this as `full-mern-stack-video`. It will automatically create this database called `full-mern-stack-video`. Then when we use this 'User' model from the `user.model.js` it will automatically create the `user-data` collection.

We want to convert the `app.get()` into an async function and throw it inside a try/catch:

```
app.post('/api/register', async (req,res) => {
	console.log(req.body)
	try{
		
	} catch(err){
		
	}
```

Copilot suggests this insert and he explains it as "Yeah this is pretty much it. That is what we want to do."

```
	try{
		const user = await User.create(req.body)
		res.send(user)
	} catch(err){
```

I'm confused on this part. The 'app' is waiting for the body to be created on the client and then it sends a response of that back to the client? Logically, it would be the 'app' creates the body and then sends it to the client. I jumped the gun on this line since he accepted both lines under that one comment. He didn't read the second line and replaces it a few seconds later.

"It's always a good practice to not just always reuse user data, but instead do something like this."

```
const user = await User.create({
			name: req.body.name,
			email: req.body.email,
			password: req.body.password
		})
```

Later in the video when he tests the website, he realizes you need to import 'User' in `app.js`: (if he was using 'TypeScript', it would have been screaming at him about this mistake.)

```
const mongoose = require('mongoose')
const User = require('./model/user.model')
```

I'm not sure on his point here either, but it must be of the effect: Write java private methods in a class to alter variable privately, so that not just any one or program can change it for the class without the class having control or being notified. Right. "Because now I know that - hey - I'm in control of what goes into the database." Let's just check: is that all the data from the user? Look at `App.js`>return()>registerUser()>response.body and see if we covered all of the elements of response.body. Yes, we did.

```
Replace 'res.send(user)' and insert into the catch:

		res.json({ status: 'ok' })
	} catch(err){
		res.json({ status: 'error', error: 'Duplicate email' })
	}
```

You can perform more validation in this catch based on like your name should be so many characters and of certain characters or what have you. Suddenly, he deletes `const user = ` from:

```
	try{
		const user = await User.create({
```

Now it reads:

```
	try{
		await User.create({
```

"This is the bare minimum you should do to handle the errors as well."

Once that is done, let's create a login route. He reroutes a duplicate `app.post()` to `/api/login`.

```
app.post('/api/login', async (req,res) => {
	try{
		await User.findOne({
			email: req.body.email,
			password: req.body.password,
		})
```

It is bad practice to store passwords in plain text. It will shock you how we fix this. We can say if we have a user, it will not fail so there is nothing to catch. Unless the mongodb connection <self fills?>. So, if user, return json is operating correctly and user exists. Else return error and false.

```
app.post('/api/login', async (req,res) => {
	const user = await User.findOne({
		email: req.body.email,
		password: req.body.password,
	})
	if(user){
		res.json({ status: 'ok', user: true })
	} else {
		res.json({ status: 'error', user: false })
})
```

The barebones code is ready. We can restart it with:

```
$ yarn dev
```

You'll get some mongodb warnings, which are fine.

We are very close to creating a basic full stack application. Let's create a simple login page.

```
$ touch /client/src/Login.js
```

(This is already made and located in /client/src/pages/Login.js for me, but I will make this specific directory to play along and delete it later.) 

I do the editing and right away he puts it into the folder `pages`. I'm sure it matches that file now anyway. It was a good exercise to follow along.

!!!! The error I get from 'yarn dev'. It gives a "address already in use". HE JUST CHANGED THE NAME OF `App.js` TO `Register.js` AND PUT IT IN THE FOLDER `full-mern-stack-video/client/src/pages`!!! THIS MAY BE MY PROBLEM. Let's delete App.js once I am sure it is referred correctly. (which, it shouldn't need to be referred since it is the main app duplicated?) Over the next few minutes, he does some file shuffling and plays with react-router-dom package. I will continue with the video and pay close attention for solutions to this error.

```
client/src/index.js:

import React from 'react'
import ReactDOM from 'react-dom'
import './index.css'
import App from './App'

ReactDOM.render(<App />, document.getElementById('root'))
He removes some files:

client/src/App.css

client/src/App.test.js

client/src/logo.svg

client/src/reportWebVitals.js

client/src/setupTests.js

client/README.md
```

Now, in the `client/src/index.js`, the `./App` is imported from the wrong place. Need to create an `App.js`, since there is no longer a file called that. While `App.js` is left blank, he installs react-router-dom, and I will run this from the `server` directory;

```
$ yarn add react-router-dom
```

The `server/package.json` does not have react in it's dependencies. Let's check the `client` folder. React is version 17.0.2. and there is a lot more dependencies here. I'll go back and remove react-router-dom from `server`. I did that, and react-router-dom is still in `client` folder. This allows us to perform react routing. That means <different?> different pages with the help of client side routing. Finally, when we deploy it inside NodeJS project data static files, we will still be doing client side routing, but that will also be supported by our server side. You will see it when that happens.

I delete all the code in `App.js` and follow along while he codes a new `App.js`.
 
```
import React from 'react'
import { BrowserRouter, Route } from 'react-router-dom'
import Login from './pages/Login'
import Register from './pages/Register'

const App = () => {
	return <div>
		<BrowserRouter>
			<Route path="/login" component={Login} />
			<Route path="/register" component={Register} />
		</BrowserRouter>
	</div>
}

export default App
```

He goes to `Login.js` and removes `import App...`.

Let's test it by opening the webpages port 3000/login and 3000/register. Hm. I restarted ubuntu server since I last checked the website, and now the website is broken. I remember something about a purple on white website with a quick start/restart server commands: PM2? Do I need to initialize the server on every boot? Every `pm2 start` command or what ever returns: 

```
[PM2][ERROR] File ecosystme.config.js not found
```

Let's read back on initializing it in Part 2. I found `pm2 start index.js` and I executed from the `server` folder successfully.

```
$ pm2 start index.js
```

Now to test the website again. No combination of port 1337|3000 or route home|login|register is working. "This site cannot be reached. Refused to connect." There must be future edits for the server side `index.js`?

He removes all `App.css` calls, since he deleted that file also.

Authentication

From server folder run: 

```
$ yarn add jsonwebtoken
```

Success. This package allows us to sign jwt tokens, retrieve them, and work with them. We need to import it in `server/index.js`. It will allow us to create a special token that only we can create and allow us to data mine the legitimacy of this user. So, in `server/index.js` > app.post() >

```
	if(user){
		const token = jwt.sign(
			{
				name: user.name,
				email: req.body.email,
			},
			'secret123' 
		)
		return res.json({ status: 'ok', user: true })
	} else {
```

So, if the user exists, we want to send them a jwt when they register. jwt is a 64 base encoded json payload with security features. At this point, if someone were to tamper with the token, it would not pass the server side check. Someone might try to hide their identity or disguise themselves as another entity to login. Once this is done, open `Login.js` and add just after the data varaiable and if the user exists, alert the user of login success or fail.

```
		const data = await response.json()

		if (data.user) {
			localStorage.setItem('token', data.user)
			alert('Login successful')
			window.location.href = '/dashboard'
		} else {
			alert('Please check your username and password')
		}
	}

	return (
```

What is the `window.location.href` doing?

PAUSE 
Let's try fixing my issues with the webpage displaying. It should at least connect and show  a blank page like before. Maybe part of the server is not running. Let's try running `pm2 restart index.js` from `server`. Seems fine. Let's try that `yarn dev` I never got to work. It has a different error now. It says I have few typos in `server/index.js`. I fixed those and nodemon automatically reapplied the code to the server when I saved the changes. Cool!



nodemon now has an error on MongoDB: `err = new ServerSelectionError();`... `error: MongoNetworkError: connect ECONNREFUSED 138.197.112.125:27017`. So I changed the MongoDB address from `localhost` to my personal server address `138.197.112.125`. The error persists. However, the webpage now displays `Cannot GET /login`! (This is a good thing. The web page is being referenced on the server. I'm not actually sure what I did to progress the webpage here.) Where did I type that in the code? I see `/login` referenced in the `App.js` file. I also see `/api/login` referenced in `server/index.js`. I see `const response = await fetch('http://localhost:1337/api/login', {` referenced by `client/src/pages/Login.js`.  I see `history.replace('/login')` referenced in `client/src/pages/Dashboard.js`. The progress on webpages being displayed is lost due to the `MongoServerError: Authentication failed` mentioned below and they no longer display any contents or blank page. The webpage currently displays:

```
502 Bad Gateway nginx/1.18.0 (Ubuntu)
```

when there is no port number given in the web address bar: http://138.197.112.125/. The webpage currently displays 

```
This site can’t be reached

138.197.112.125 refused to connect.

Try:

Checking the connection
Checking the proxy and the firewall
ERR_CONNECTION_REFUSED

 when the port number is given and or any path after in the web address bar: http://138.197.112.125:1337/register.
```


Let's try to get the MongoDB connected: `error: MongoNetworkError: connect ECONNREFUSED`. Let's google `mongodb econnrefused`. Let's try checking that mongodb is running: `service mongod status` aka `pgrep mongo`. No results. So I need to start mongo? Let's go back and find where he started mongo. Ok, if I go back over Part 2, I found a short clip of him changing the mongoose.connect() address to that really long one. I should have it recorded on my first page. I copy pasted that address into the code: `mongoose.connect('mongodb+srv://doadmin:<passwordRedacted>@db-mongodb-nyc3-81708-d674af5d.mongo.ondigitalocean.com/admin')`. Ran `yarn dev`. New error! Progress.

"Password cannot be empty". I'm pretty sure I left the password off when I was troubleshooting before. So, I will login to digitalocean.com and get that put into the code, and update the other doc. It has successfully connect to mongodb with a new error. `yarn dev` is much snappier than before on issuing this error. This is probably due to not timing out from login requests. 

New error: "MongoServerError: Authentication failed." I'm sure my username and server password are correct. I'm at a loss for now. Will revisit the issue after working through more of the videos. I've watched through both videos, the problem seems to be with the username and password. A stack overflow page mentioned I might be using a database hosting platform password instead of database user password, but I haven't setup any users yet? Ah, on the DigitalOcean.com website, I do have one user setup by default. The password I am currently using is most likely the 'database', 'server' and/or 'cluster' password as I do use that to port in as root.** What if I enter no password for the user? An old error occurs: "Error: listen EADDRINUSE: address already in use :::1337". Does this mean there is no password for this user? I did write before when I created the database: "Click 'show password' button. > It seems I have not entered a password yet. That must have been covered in the first video of the series."

THE ANSWER IS, to return to the website of digitalocean and reset the password for the user through the site, copy it, and paste it into the `mongoose.connect()` login command. This leaves the `yarn nodemon index.js` alias here `yarn dev` returning:

```
[nodemon] restarting due to changes...
[nodemon] starting `node index.js`
[nodemon] restarting due to changes...
[nodemon] starting `node index.js`
Server started on port 1337
```

and it hangs open without the prompt returning. Now, we are left with an empty webpage. This is the next problem because in the video, his webpage displays "Cannot GET /login" only, but my webpage does not display anything.

One page mentions not to put creds in the URI (maybe a future addition):

``
mongoose.connect(mongodb+srv://clusterAnything.mongodb.net/test?retryWrites=true&w=majority, { user: process.env.MONGO_USER, pass: process.env.MONGO_PASSWORD, useNewUrlParser: true, useUnifiedTopology: true })
``

A friend said to check the HTMX file. Let's try googling for that: mongodb htmx, htmx install. I found `https://htmx.org/docs/` and looked at the install using npm section. It mentions the `node_modules/htmx.org/` folder, so I look for and don't find `htmx` in my `client/node_modules/` and `server/node_modules/`, therefore we are not using it here.

UNPAUSE 

The "MongoServerError: Authentication failed." error has been solved. The website is not displaying anything at all. I found a great tip to check the 'browser console'. The console has 3 errors:

```
main.e6c13ad2.css:1     Failed to load resource: net::ERR_CONNECTION_REFUSED
main.8ba555e8.js:1     Failed to load resource: net::ERR_CONNECTION_REFUSED
favicon.ico:1     Failed to load resource: net::ERR_CONNECTION_REFUSED
```

"Failed ...REFUSED" is caused by not turning the server on.

Turn the server on using command `yarn dev` aka `yarn nodemon index.js` from the root/full-mern-stack-video/server/ folder. Receive error:

```
main.8ba555e8.js:1 Uncaught SyntaxError: Unexpected token '<'
```

If I open the browser console, I will view the 'console tab' in Chrome. I click on 'Network' tab, I see a work flow of files that were called. The browser calls the web address "http://138.197.112.125:1337/login", which references 'main.8ba555e8.js' in /server/static/static/js/, which references 'main.e6c13ad2.css' . I think the error is referring to a line in the 'main...js' file. Unfortunately, all that code is on one line; hence the reference to 'main...js:1:1'.

```
"https://idiallo.com/javascript/uncaught-syntaxerror-unexpected-token#n" claims: 

Here the interpreter was expecting json, but it received < or HTML. If you check the response on your network developer tab, you will see that the response is HTML.

Another way you can get this error is if you add a script tag and have the src return HTML:

<script src="index.html"></script>
All it means is that the interpreter is expecting JavaScript or JSON and you are feeding it HTML/XML. If you don't think you are returning HTML, check if you are not getting a 404.

```
<!DOCTYPE html>
<html>
...
```

How do I fix it?
Check the src path to your JavaScript to make sure it is correct. If you are making an Ajax request also check the path. Either the path is incorrect, or the file doesn't exist.

Let's look into this.