Part 2 (First Video Watched)
Influence
I've been studying Java and decided to learn to create a web hosted remote website or application to show my abilities and or learn more.  My go to tutorial hosting platform is Youtube. So, I searched for "how to deploy first mern full stack application".

The first video listed sounds like the best fit. It is under 30 minutes with the right title.

[Build and Deploy a MERN Stack Application | Complete MERN Stack Tutorial](https://www.youtube.com/watch?v=2kvA6Ba3fWo)

This video is part 2 of 3.
Part 1 seems to be creating the node.js and react files from scratch.

[MERN Stack Full Tutorial | User authentication, JWT, Node.js, MongoDB, React and more](https://www.youtube.com/watch?v=Ejg7es3ba2k)

Part 3 covers CI/CD for managing and easing updates and editing while in the production environment/have a deployed environment.

[How GitHub Actions Work? CI/CD Pipelines Explained!](https://www.youtube.com/watch?v=aFEG_nF9n94)



I'll follow the instructions in this video to reach a deployed application that I can manipulate for my own.

He suggested signing up for [digitalocean.com](https://slimwiki.com/infinitum/digitalocean-com) as it is much simpler to deploy than other sites, such as AWS. (DigitalOcean offers a standalone downloadable CLI(command line interface)) (aside: digitalocean has an API (application programming interface: the same method used by Minecraft for people to communicate between mods. It adds a simplification to the process so that every one that wants to directly interact with a program doesn't have to reverse engineer and inject code to work directly with the application.)

I followed his instructions for deploying a 'droplet' and had the site install ubuntu and clone his personal MERN stack repo from github.com.

It gave me an IP address which I use to SSH from terminal in windows. (glad SSH is standard on windows cmd now)

So I SSH into the instance as root.
```
$ ssh root@<IP>
```
**In digitalocean, there is no firewall applied by default. So, need to address that in the future.**



In the deployed host environment, I cloned the mern project.
```
root@ubuntu...~/$ git clone https://github.com/codedamn/full-mern-stack-video
```

Setup Node

But, node isn't installed yet. The steps to set up node are as follows.
```
$ apt-get update && apt-get install npm
```

Once that completes, check the version of node.
```
$ npm -v
```

For me, there is an error. Node can't be found. (Forgot which error.) A quick copy paste into google found a solution: Ubuntu 18.04 isn't able to handle this newer version of Node. The answer to this would be to roll back the version of node or upgrade ubuntu. so i decided to upgrade ubuntu to have the same version experience as the tutorial.

I googled, "how to upgrade Ubuntu to 20.04" and followed the instructions on the terminal logged into the server. The first result was Ubuntu official documentation, but I found it to beat around the bush too much and lacked volume in commands. The second listing https://www.cyberciti.biz/faq/upgrade-ubuntu-18-04-to-20-04-lts-using-command-line/ had the commands I was looking for and I executed in this order.
```
$ apt update
$ apt list --upgradable
$ apt upgrade
$ reboot
$ apt --purge autoremove
$ apt install update-manager-core
$ do-release-upgrade
$ reboot
```
This kicked me off the server. So, ssh back in and continue.

Check Ubuntu version
```
$ lsb_release -a
```
Ubuntu is installed. Now check node version.
```
$ npm -v
```
Terminal displays the version of node now. Next is to install the node version manager.
```
$ npm i -g n
$ n latest
```
Now reboot the terminal environment by logging out of the server and ssh back into it. Now node -v displays a version.
```
$ node -v
```
For this project, we will use yarn instead of npm. So, let's install the first version of yarn: Move into the client folder.
```
$ cd client/
```
install yarn.
```
$ npm i -g yarn@1
```
I guess '@1' means 1st version. We ideally would want one of the two folders serving our purposes instead of a client and server folder. We would rather the server folder serve the yarn to us. If we look in our application now, specifically at /server/index.js., we will see we are not served anything when we hit the 'get route' routine. We have to add a condition and send the index.html from build folder by inserting the following code just before app.listen().

apt.get('*', () => {
     // send the index.html from build folder
})
The tutor expresses the above code needed to be added at this time only. If we look at the folders in this directory, 'ls', we will see we have the 'node_modules' are installed. Let's look in the /client/package.json and we will see a command called 'build'. Lets execute from the client folder:



Yarn Build
```
$ yarn build
```

Here I run into another error:

node:internal/modules/cjs/loader:58511-mern-stack-video/client# yarn build
throw e;
Error [ERR_PACKAGE_PATH_NOT_EXPORTED] Package subpath './lib/tokenize' is not defined by 'exports' in /root/full-mern-stack-video/client/node_modules/postcss-safe-parser/node-modules/postcss/package.json
1. Do we not have the modules after all?

2. is there not a package in the path? it's probably correct

Lets try googling the error.

(I believe I lost my notes on updating npm. I updated the npm and the yarn build output a different error. so the 1st error was resolved.)

The new error is:

Error: error:0308010C:digital envelope routines::unsupported ... 
opensslErrorStack: [ 'error:030000086:digital envelope routines::initialization error' ], library: 'digital envelope routines', reason: 'unsupported', code: 'ERR_OSSL_EVP_UNSUPPORTED'
https://stackoverflow.com/questions/69692842/error-message-error0308010cdigital-envelope-routinesunsupported/73465262#73465262

This source suggests to try the 1 of 2 things:

1. downgrade to Node.js v16. I'm on v19.7.0. Which I don't want to do because I want to be on the most recent LTS version. Which I just realized I am not on the most recent LTS version.

2. Enable legacy OpenSSL provider. Which I also don't want to do because I will be running with known insecure openssl.

$ export NODE_OPTIONS=--openssl-legacy-provider
And it is further dissuaded by this comment:

"Downgrading to 16.13.0 is not enough, and it still won't let you use --openssl-legacy-provider. To use this parameter, you must be on v17 and up, and the parameter must be placed inside your package.json, it won't allow you to just place it in the NODE_OPTIONS env var for security reasons. And then it still doesn't work. This will only become a bigger problem as more people move onto the v16 LTS as a lot of projects still depend on Webpack 4"

Someone mentioned to follow Ashok's advice so I found Ashok's comment on this page and will try that.

1. install nvm (if it's not installed, which it is not on my server)

[Install Node.js Locally with Node Version Manager (nvm)](https://slimwiki.com/infinitum/install-node-js-locally-with-node-version-manager-nvm)

2. nvm install 16.13.0 (or LTS), but now LTS is v18. So, let's figure out how to install the latest v18.



Let's install NVM
I see a few websites linking this command for Ubuntu 20.04. Making sure it isn't some random person linking his personal library like in one of the top google results, it looks like the main project is hosted on github and lists the command

$ curl -o- [https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.3/install.sh | bash](https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.3/install.sh%C2%A0%7C%C2%A0bash)
$ nvm -v
gives me '0.39.3'. Also, as recommended by the project page:

$ command -v nvm
returns 'nvm' as predicted. Let's see which versions are available to be installed:

$ nvm ls-remote
it printed a huge list of all available versions to my terminal. It lists the latest LTS called Hydrogen v18.14.2 (Node), and that is what I will aim to install, set default, and run.

Currently running v19.7.0 node output from 'node -v'.

OK! After some further reading, I came across exactly what I needed to save time: "To get the latest LTS version of node and migrate your existing installed packages, use"

$ nvm install 'lts/*' --reinstall-packages-from=current
Perfect!

Now using node v18.14.2 (npm v9.5.0)
Creating default alias: default -> lts/* (-> v18.14.2)
Let's see which versions are installed.

$ nvm ls
It looks like this is the only version of node installed at this time.

NVM is installed correctly. Now what? Try 'yarn build' again? The same error occurred.



Let's try changing the Webpack
David is the 3rd comment on this stackoverflow page. He says something along the lines of: Since downgrading the node version would expose this project to security holes in the [SSL (Secure Sockets Layer) is a protocol for establishing secure links between networked computers. ] provider. This fix also broke related packages in NPM. If you upgrade Node without also upgrading SSL packages in package.json, you will get this envelope error.

He says using the following command will fix most users' problem. He warns that more complex builds could pull in more insecurities that can potentially break the project by using this command. He also notes that yarn users may yield incomplete results.
```
$ npm audit fix --force
```
For the reason of potentially increasing security risk, I will try to pursue changing the Webpack config file. I will try to find out the version of Webpack I have installed. Ricky's answer from 2017 suggests trying these commands:
```
$ webpack -version
$ webpack -v
$ npm list webpack
$ yarn list webpack
```
`webpack --v` resulted in 'webpack not installed'. So I tried npm and get the version 4.44.2. Oh, `webpack -v` gives me the correct version, as well as `yarn list`.

I don't understand where the webpack.config.js file is. It seems I need to make one, but I dare not at my experience level.

Luke Hutchison replies to David with: `npm audit fix --force` is the only thing that worked for me, but I also had to upgrade all package dependencies in my project first:

https://nodejs.dev/en/learn/update-all-the-nodejs-dependencies-to-their-latest-version/

So, Let us try updating the Node.js dependencies before continuing the Webpack update.

(I end up not changing anything to do with 'webpack')



Update Node.js Dependencies
Luke Hutchison's link is a 'page not found.' 'vanowm' said npm update did the trick. I think I did that already but I'm tired so I'll try it again. Yes, it was already up to date. force fix didn't fix vanowm's problem so maybe it is a dependency of both commands to fix this problem. Well, maybe I can try the following command to light handedly try to fix the problem.
```
$ npm audit fix
```
Vadorequest says yarn users will have to use npm to fix this. Here is their link to supporting documentation. Stackoverflow: '[is there a yarn alternative for npm audit?](https://stackoverflow.com/questions/51732435/is-there-a-yarn-alternative-for-npm-audit)' asked 4 years 7 months ago. Comment under question mentions it is handled by yarn now. Let's aim for using yarn to fix it.

https://alfilatov.com/posts/how-to-fix-security-vulnerabilities-in-npm-yarn-dependencies/

This site mentions a `yarn update`. I haven't done that yet. This command doesn't work in the master folders of 'client' or in 'client'. Here, it says to run `npm audit fix` without '--force' as '--force' will introduce dependencies that may not be compatible with current dependencies. I will now try this command from the project root directory. Return: 'up to date'.

Sahil Jain says to reinstall the package to its newer version by using
```
$ yarn add <package_name>
```
He says to read about the issue here:

https://alfilatov.com/posts/how-to-fix-security-vulnerabilities-in-npm-yarn-dependencies/

This page is to follow up on the `yarn audit fix` command request. Everyone says it doesn't exist. Let me try it in case it exists now and I haven't seen it yet.
```
$ yarn audit fix
yarn audit v1.22.19
warning package.json: No license field
info No lockfile found.
warning No license field
warning [nvm@0.0.4](mailto:nvm@0.0.4): This is NOT the correct nvm. Visit https://nvm.sh/ and use the curl command to install it.
0 vulnerabilities found - Packages audited: 2
Done in 0.50s.
```
Does this mean the command exists? Lets try the more general 'yarn audit.' Result: it's the same output. Why is the nvm v0.0.4? A google for this question #1 results in yet another reference to "yarn-audit-fix". There are multiple references to this code called "yarn-audit-fix".

https://www.npmjs.com/package/yarn-audit-fix/v/7.1.1

Let's give it a whirl. It claims to "Apply npm audit fix logic to yarn.lock ". Actually, it doesn't even see any vulnerabilities. Let's check the yarn version and see if it is up to date. It is v1.22.19.

The following website says 'yarn upgrade' will update dependencies to their latest version. Let's try that in the project root directory. Result: "No lock file in this directory. Run 'yarn install'  to generate one." But I already have that file somewhere. It's in the client file and server file. Result: "Your project contains lock files generated by tools other than Yarn and you should not mix package managers to avoid resolution consistencies caused by unsynchronized lock files. To remove this warning, remove package-lock.json"  Then it proceeds to resolve packages.  It's doing a lot of stuff. There is a lot of warnings, and 954 new dependencies.

https://classic.yarnpkg.com/lang/en/docs/cli/upgrade/

Let's try `yarn build` now. 
```
$ yarn build
```
The same envelope error persists. Let's go for the yarn-audit-fix.

I see mention of deleting package-lock.json to avoid dependency desync.

I googled: 'can i have a package-lock.json and use yarn'.

1st result, says yarn natively imports dependencies from package-lock.json via the command:
```
$ yarn import
```
https://github.com/imsnif/synp

I tried to import to yarn. Result: "Lockfile already exists, not importing."

So, I googled: 'should I delete yarn lock file and import'.

1st result says: "No need to delete the lock file, just run 'yarn' and it will update all dependencies."

https://stackoverflow.com/questions/60509429/is-it-a-good-idea-to-delete-yarn-lock-and-generate-it-again-by-running-yarn-inst#:~:text=No%20need%20to%20delete%20the,it'll%20update%20all%20dependencies.



Upgrade to Webpack5(... but I never did?)
I checked to see if I have webpack installed: 'webpack -v' results in command not found. 'npm list webpack' results in nothing also. So, what is handling this issue? Do I even need webpack to start a MERN? I google: 'will webpack solve digital envelope routines unsupported'.

https://www.freecodecamp.org/news/error-error-0308010c-digital-envelope-routines-unsupported-node-error-solved/

says to upgrade 'react scripts' to version 5+. Let's check the version I have: I check the JSON file in /full-mern-stack-video/client/ and it says "react-scripts": "4.0.3". To update, execute 2 commands:
```
$ npm uninstall react-scripts
$ npm install react-scripts
```
I execute in the root project directory and it says "up to date, audited 3 packages in 381ms   found 0 vulnerabilities". I installed it here also, and it did a bunch of things and now i have 6 vulnerabilities. It created JSON files in the root directory which doesn't match the youtube video, so I will uninstall and try again in the 'client' folder. I had just uninstalled 1413 packages from the root directory. Uninstalling in the client directory didn't remove any files, as if it wasn't installed.

Ah, I had tried to execute on 'client' from the root directory and it must have not changed directories for executing the command: 'npm uninstall full-mern-stack-video/client/react-scripts'. Now it did a lot of stuff leaving 1 moderate vulnerability. So let's reinstall here in the 'client' folder. THANK GOODNESS! NOW IT SAYS I HAVE VULNERABILITIES!!! That has been missing this whole time. Running 'npm audit fix' now. I still have the 7 vulnerabilities that "can" be fixed with 'npm audit fix --force", but I'll try to run 'yarn build' anyway. I got a different error!:

Module not found: Error: Can't resolve 'util' in /root/full-mern-stack-video/client/node_modules/jws/lib
BREAKING CHANGE: webpack < 5 used to include polyfills for node.js core modules by default. This is no longer the case. Verify if you need this module and configure a polyfill for it.
If you want to include a polyfill, you need to:
- add a fallback 'resolve.fallback: { "util": reuire.resolve("util/")}'
- install 'util'
If you don't want to include a polyfill, you can use an empty module like this: resolve.fallback:{"util":false}
Now I can close all those tabs dealing with that 'digital envelope routines unsupported' error, but now I have 7 vulnerabilities I will need to take care of in the future. But for right now, I just want to get this running.

I will now remove 'package-lock.json' from 'client' folder as it is not in the youtube video when he executes his yarn build. And run 'yarn build' now. The error changed to "Can't resolve 'stream'". I tried running npm audit fix, and it failed because it needs a lock file to process, the 'package-lock.json' file. So now I can try running the yarn audit. It says 4 vulnerabilities found. I will reimplement the npm audit: 'npm i --package-lock-only'. 'yarn build' error is now "Can't resolve 'stream'".

'yarn list webpack' resolves to v1.22.19. Maybe I ran this command from root before instead of the 'client' folder, but now 'npm list webpack' and 'webpack -v' are showing versions also from the 'client' folder.

What are polyfills? Pollyfills allow you to use features that are not supported by the browser by using a backfill that mimics the desired behavior using supported APIs.

'npm i stream' is said to work for the problem of 'module not found' as mentioned in the following website.

https://github.com/crypto-browserify/cipher-base/issues/10

Let's try that now. I ran command 'npm i stream' in the root directory and it installed 2 packages. Then I moved to 'client' folder and ran 'yarn build'. It says "Can't resolve 'util'..." So I ran 'npm i unitl' in the 'client' folder, and it installed 2 packages and told me there are 7 vulnerabilities.

Let's try `$ yarn build` again. It says, `Can't resolve 'buffer'...`. So let's
```
$ npm i buffer
added 3 packages
```
```
$ yarn build
can't resolve 'crypto'
```
```
$ npm i crypto
This package is no longer supported. It's now a built-in Node module. If you've depended on crypto, you should switch to the one that's built-in.
```
```
yarn build
Can't resolve 'crypto'
```
Let's try doing the description it has given me for each 'yarn build' error: 
```
If you want to include a polyfill, you need to:
        - add a fallback 'resolve.fallback: { "crypto": require.resolve("crypto-browserify") }'
        - install 'crypto-browserify'
If you don't want to include a polyfill, you can use an empty module like this:
        resolve.fallback: { "crypto": false }
```
Google: 'yarn module not found crypto'. 1st result: 

https://stackoverflow.com/questions/68271637/module-not-found-error-cant-resolve-crypto-in

Let's try the top comment:
So I was googling this issue and had a LOT of problems finding a solution. So i would like to share it with you:

First of all this can happen not only with crypto but other stuff like http, https, os and so on.

Check if the packet (this case crypto-browserify is installed) There should be a folder node_modules\crypto-browserify

If it doesnt exist: npm install crypto browsrify, then yarn add @[types/node@15.12.5](mailto:types%2Fnode@15.12.5) -D (for this node version)

In node_modules\crypto-browserify edit package.json and add
```
 , 
 "optionalDependencies": {},
 "browser": {
   "crypto": false
 },
```
(after devDependencies)

under tsconfig.json add
```
"compilerOptions": {
"paths":{
   "crypto":["node_modules/crypto-browserify"],
   "http":["node_modules/stream-http"],
   "https":["node_modules/https-browserify"]
   },
under angluar.json add
"architect": {
   "build": {
   "builder": "@angular-devkit/build-angular:browser",
   "options": {
      "allowedCommonJsDependencies": ["crypto"],
      "allowedCommonJsDependencies": ["http"],
      "allowedCommonJsDependencies": ["https"],
```
Did some random cleanup here: `rm -r ~/node_modules package-lock.json package.json`.

Now the ~ folder has only folders: full-mern-stack-video and snap.

Step 1: Check to see if the packet is installed: crypto-browserify (the folder /client/node_modules/crypto-browserify should exist). No, but folder 'crypto' is there. Probably from when I `npm i crypto` from the 'client' folder. Since I am not supposed to use 'crypto', I will uninstall it: `npm uninstall crypto`.

Step 2:
```
$ npm i crypto-browserify
npm ERR! code E404
npm ERR! 404 Not Found - GET https://registry.npmjs.org/crpyto-browserify - Not found
npm ERR! 404
npm ERR! 404  'crpyto-browserify@*' is not in this registry.
npm ERR! 404
npm ERR! 404 Note that you can also install from a
npm ERR! 404 tarball, folder, http url, or git url.

npm ERR! A complete log of this run can be found in:
npm ERR!     /root/.npm/_logs/2023-03-11T08_02_20_073Z-debug-0.log
```
I didn't follow the directions exactly on purpose. I thought that it was a typo because 'browserify' is spelled 'browsrify' and it is two arguements, 'crypto' and 'browsrify', instead of one arguement, 'crypto-browsrify'. I will now try the 2 arguement method, which will, I assume, reinstall 'crypto'. Result: 'browsrify@' is not in this registry.

`npm i crypto browserify`. Success. New warning of deprecation: 
```
[querystring@0.2.0](mailto:querystring@0.2.0): The querystring API is considered Legacy. new code shoulde use the URLSearchParams API instead. added 131 packages.
```

Step 3: `yarn add @[types/node@15.12.5]`(mailto:types%2Fnode@15.12.5) -D `I assume I change the version in the command to the version of node I am currently using. Speaking of, how old is this answer? Only 1 year 8 months. I would consider this optimal, if not current.
```
$ node -v
v18.14.2
Executed. Working. Fetching 1321 packages. Linking 34,726 dependencies. Done.
```
Step 4: navigate to node_modules/crypto-browserify and edit package.json. Success. Now to relearn how to edit server files: notepad++. ctrl+f 'optionalD', there it is. This snippet is already there.

Step 5: navigate to tsconfig.json. Where is this file? Google: 'where is tsconfig.json react'. 2nd result: "It is in the root of your project folder... If it isn't make one as below."

https://stackoverflow.com/questions/60220648/where-can-i-find-tsconfig-json-file-in-my-react-native-project

https://facebook.github.io/react-native/docs/typescript
```
{
  "compilerOptions": {
    "allowJs": true,
    "allowSyntheticDefaultImports": true,
    "esModuleInterop": true,
    "isolatedModules": true,
    "jsx": "react",
    "lib": ["es6"],
    "moduleResolution": "node",
    "noEmit": true,
    "strict": true,
    "target": "esnext"
  },
  "exclude": [
    "node_modules",
    "babel.config.js",
    "metro.config.js",
    "jest.config.js"
  ]
}
```
```
$ cd ~
$ touch tsconfig.json
```
Open in notepad++, paste, edit, saved.

Step 6: edit angular.json. Where is this file?  Hang on. MERN... MEAN.... Doesn't angular take the place of react? Am I configging the wrong program? If I scroll down this blog page to the 2nd comment, I will see "fallback" for ReactJS... the same "fallback" that is mentioned in the command line errors. I should switch to this method. Let's undo some stuff I did, but leave the package installed as that is step 1 of the new method.

Step 1: undo stuff. I'll delete tsconfig.json. I guess that is all I will undo.

Step 2: install crypto-browserify (I'm not going to do this as it's already installed)

Step 3: edit webpack.config.js located in node_modules/react-scripts/config/ . And add code to it:
```
module.exports = function (webpackEnv) {
  ...
  return {
   ...
    resolve: {
      ...
      fallback: {
        // Here paste
        crypto: require.resolve("crypto-browserify"),

      },
    },
  };
};
```
Oh, look! The 'fallback' mentioned in command line errors. Ok, opening in notepad++, ctrl+f 'module.e', scrolled allllll the waaaay doooown past stuuufff to 'return{', then down past 'target:' past 'output:' past 'optimization: ... cache: ... resolve: ... alias: ...' and after 'plugins:', I created 'fallback:', edit, saved. "This solution works with warnings." 

`yarn build`?


## It built... 
```
yarn run v1.22.19pu-1gb-nyc3-01:~# cd full-mern-stack-video/client/
$ react-scripts build
Creating an optimized production build... react-router/
Compiled with warnings.act-is/            react-router-dom/
react-dom/           react-refresh/       react-scripts/
[eslint] tu-s-1vcpu-1gb-nyc3-01:~/full-mern-stack-video/client# ls node_modules/react-scripts/con
src/pages/Dashboard.js
  Line 36:5:  React Hook useEffect has a missing dependency: 'history'. Either include it or remove the dependency array  react-hooks/exhaustive-depserver.config.js
root@ubuntu-s-1vcpu-1gb-nyc3-01:~/full-mern-stack-video/client# yarn build
Search for the keywords to learn more about each warning.
To ignore, add // eslint-disable-next-line to the line before.

File sizes after gzip:

  206.82 kB  build/static/js/main.8ba555e8.js
  264 B      build/static/css/main.e6c13ad2.css

The project was built assuming it is hosted at /.
You can control this with the homepage field in your package.json.

The build folder is ready to be deployed.
You may serve it with a static server:

  yarn global add serve
  serve -s build

Find out more about deployment here:

  https://cra.link/deployment

Done in 45.12s.
```
I guess I can reference the youtube video again and close all those tabs related to 'yarn build'.

Step 1: "Now, in the build folder, we have all we need to serve a static location in terms of the website." Now we will move the build folder into the server folder and call it 'static' because we want the server to handle everything, not client and server: 'mv build/ ../server/static'. Success.

Step 2: Move into the 'server' folder and execute 'yarn' to install all the modules the server will need.

Step 3: edit 'index.js' in 'server' folder and set port to '80':
```
app.listen(80, () => {
     console.log('Server started on 1337')
})
```
My 'index.js' has "app.get()" and his doesn't. Let's go back and look where the 'index.js' is located when I added the "app.get()". Video timestamp 10:37. It's the same file, but I think he never saved the file. Maybe it was like a note taking method to show us what 'yarn build' 'mv build/ ../server/static' will result us.  It was only about 3 minutes in the video.

He says, "Ideally we would not have two folders to operate, but just the server folder to serve this yarn/front end folder to us. If you look inside our application(server/index.js), you will see we do serve anything when get() is called. This is why we added a get() "condition" to the 'index.js' file. Ideally all of these steps would go into a continuous indication pipeline like github actions. But we will start slowly on the server side and eventually shift it to a CSCD company pipeline where you don't have to worry about anything at all. We need to configure the server repository. We just need the get() method, and a way to start and restart the server using (VM2?). We need to serve the statics, and we can do that by passing it through a middleware called express(I personally have no idea what express is). Add "app.use(express.static('static')) just after "app.use(express.json())".  The 'static' is the folder name in the 'server' folder. 

I think the get() method is supposed to remain in the file since there will not be a required get() method if we do not save it. Watching the video, in the middle of nginx chapter, he adds the get() method with more substance later. I will leave the get() method in unless I run into an error that seems related to calling on port 80.

So, I edit the 'server/index.js' to have:
```
app.use(express.json())
app.use(express.static('static')) //the expression inside the apostrophes is the file name.

mongoose.connect('mongodb://localhost:27017/full-mern-stack-video')
```
```
$ node index.js
```
should be a mongodb error," he says, "of course', like I should know why haha. I see:
```
MongoNetworkError: failed to connect to server
```
There is a deprecation warning for future reference:
```
(node:184380) DeprecationWarning: current URL string parser is deprecated, and will be removed in a future version. To use the new parser, pass option { useNewUrlParser: true } to MongoClient.connect.
(Use `node --trace-deprecation ...` to show where the warning was created)
(node:184380) [MONGODB DRIVER] Warning: Current Server Discovery and Monitoring engine is deprecated, and will be removed in a future version. To use the new Server Discover and Monitoring engine, pass option { useUnifiedTopology: true } to the MongoClient constructor.
Server started on 1337
/root/full-mern-stack-video/server/node_modules/mongodb/lib/core/topologies/server.js:441
          new MongoNetworkError(
          ^
```
"The good thing about node is you would not expect this to fail if this was before node v14 or v15. Afterward the promise actually crash our application, which is a good thing, because we cannot start the application if the database is down or the promise is failing.  So, the next thing is we need to install MongoDB."



Installing MongoDB (11:51)
We have 2 options. 1. We can install it on the main server. 2. Usually you should go for having a managed database, a better option if money is not a constraint and if you have the ability to use a managed database.

We are doing 2. Go to digitalocean > this project > green 'create' button drops down a menu > databases. You will see digitalocean provides a managed MongoDB. It provides a managed MongoDB 1GB ram, 1 cpu, 15 GB SSD for $15/mo. You can remain as a raw compute at $5/mo for the same specs, but then it won't be managed. You won't have to worry about data loss or the database going down, the disk filling up and crashing from that. *Check to see if digitalocean provides backups for no extra: it looks like it offers backup instances for the DB in case there is an outage, two other nodes will be available for $15/mo.

It advertises the following advantages:

Point in time recovery (PITR)
Automated Failover and Failback
Logging & Metrics Dashboard
Zero-Downtime Scaling and Forking
Automated Maintenance
I'll choose the NY server since that is where my server is already hosted. MongoDB is v6 here.

Let's take a quick look around the digitalocean database environment to see what information it provides. First thing I see is a warning under 'Trusted Sources'. It says the cluster is open to all incoming connections. The VPC network is set to NY: 'default-nyc3 10.108.0.0/20. The current version is MongoDB v6. It provides a few guiding steps to take and secure the database. There are tabs for insights, logs, users and databases, and settings. It provides connection details: public network or VPC network, connection parameters, database connection details like username password hostAddress databaseName connectionTroubleshooting managedDatabaseDocumentation aCopyFunction.

While the website is setting up the database, we can configure it, install PM2, and install Nginx.

From 'server' folder, command 'ls' results match the youtube video.

When the database is ready, make the changes following the quick start guide digitalocean supplies us. Under project resources, click the database cluster > click the 'Get Started' button > Step 1 gets crossed off and step 2 "Secure this database cluster" gives us a text field to supply trusted sources, click the text field > a dropdown of autopopulated sources is listed, select this project's server, this database cluster is now secure > click button "Continue securing this database" > connection details is brought up.

Click 'show password' button. > It seems I have not entered a password yet. That must have been covered in the first video of the series.

"To restrict connections to trusted sources, add at least one inbound source below. When you do, all other public and private connections will be denied."

Why is this so important? 



Restrict Incoming Connections
You can greatly decrease the likelihood of a security breach by restricting which DigitalOcean resources or external IP addresses are allowed to access the nodes in a cluster. This prevents brute force password and denial-of-service attacks from any server not explicitly permitted to connect.
Typically, only the application servers are allowed to connect to the database cluster. Users access the public-facing site, and the public-facing server authenticates and manages database connections in turn.


Now we will add the database cluster connection details to the project by editing the 'server' folder 'index.js' file. timestamp 18:07.

$ nano ~/full-mern-stack-video/server/index.js
Comment out and edit in:

//mongoose.connect('mongodb://localhost:27017/full-mern-stack-video')
mongoose.connect('mongodb+srv://doadmin:<password_redacted>@db-mongodb-nyc3-81708-d674af5d.mongo.ondigitalocean.com/admin')
The following is the format for the mongoose.connect() line. Except the <host> includes "mongodb+srv" on the front of it and the '<username>:<password>' needs to be spliced into it just after the '://'. I tried putting in the default mongodb port 27017, but mongo server said "mongodb+srv URI cannot have port number".

mongoose.connect('mongodb+srv://<username>:<server_password>@<host>/<database>
and change the port to 80 from 1337, because we are redirecting all our traffic to Nginx and Nginx is listening to port 80?

These values are displayed on digitalocean database cluster connection details: <username>,<password>,<host>,<database>.

app.listen(1337, () => {
     console.log('Server started on 1337')
})
Try relaunching the static website from the 'server' folder.

$ node index.js
Return: Error. Since I do not have a password, let's try <username>:<host>. Returns same exact error.

/root/full-mern-stack-video/server/node_modules/mongodb/lib/url_parser.js:33
    return callback(new Error('URI does not have hostname, domain name and tld'));
This is the error the videographer had. His was caused and fixed by swapping the location of symbols '@' and ':' between the <user> and <host>.

I'll try it without <username>:<password>. Looks like it is working, and the error is gone. *I need to see how to add a password eventually. Digitalocean does not save passwords thus requires a password reset or new user and password. Now that it seems to match the video's output (only showing deprecation warnings and not returning to CLI working directory) we refresh the webpage and should see a blank webpage. Success, it shows a blank webpage after completely loading. *timestamp: 19:15. Since it is blank, let us test a subdirectory: <ip>/login.

The video webpage displays "Cannot GET /login", but my webpage hangs and doesn't finish loading on the blank page. Let's continue anyway. I got a 504 Gateway Time-out when this page finished loading/timed out. Video says "After we refresh the page, you see we get nothing because we don't have anything configured under homepage. But you can see the obvious problem now. Because we are serving this bundle from the server, this route is handled by NodeJS processor. It cannot find an inside static folder so nothing happens. One more thing you need to do in the server file (index.js) is setup the get() method."

$ nano index.js
Edit, and we may also have to import the file packets:

const path = require('path')
const express = require('express')
...
app.get('*', (req, res) => {
     res.sendFile(path.join(__dirname,  static/index.html'))
})
For all routes ('*'). With these changes, the login page should display login text fields and buttons. My webpage still has a 504 gateway timeout.

Of course, again, I did not save the app.get() in 'index.js'. Now the pseudo code we wrote for app.get() makes sense to me: for all paths typed into a browser address bar to this website, the 'index.html' (here it is superseded by index.js) is referred to for directions. After fixing that, it loaded a blank page and did not timeout. I think it returns blank because I have not worked through the first video and the three pages listed in the 'App.js' file are probably created there. The fact it does not timeout gives my an indication that the website is processing correctly.

On every single route (website directory), we are redirecting to the React app (App.js). By looking at the video, he is highlighting the react file that should be referenced by all routes, and it looks like the file is 'client/src/App.js'. Inspecting the 'App.js' file shows it is noticeably different than the video's file. I may have to post-pone this video until I work through the 1st video. Regardless, I will try to continue here. At this time, he is configuring PM2 @ timestamp 21:52. (See below) Then he will install Nginx. (See below)

Configure PM2 (21:52)

$ cd ~/full-mern-stack-video/server/
$ pm2 start index.js
And that's it. PM2 will now take care of NodeJS processes and ensure it doesn't go down or restart it if it does go down. Anytime you want to take a look at what's running or not running use:

$ pm2 list


EADDRINUSE error

(This error was caused by not changing the port from 80 to 1337 which happened by not saving the file when I made the edits.)

The video does not have this error.

node:events:491
      throw er; // Unhandled 'error' event
      ^

Error: listen EADDRINUSE: address already in use :::80
    at Server.setupListenHandle [as _listen2] (node:net:1740:16)
    at listenInCluster (node:net:1788:12)
    at Server.listen (node:net:1876:7)
    at Function.listen (/root/full-mern-stack-video/server/node_modules/express/lib/application.js:618:24)
    at Object.<anonymous> (/root/full-mern-stack-video/server/index.js:105:5)
    at Module._compile (node:internal/modules/cjs/loader:1254:14)
    at Module._extensions..js (node:internal/modules/cjs/loader:1308:10)
    at Module.load (node:internal/modules/cjs/loader:1117:32)
    at Module._load (node:internal/modules/cjs/loader:958:12)
    at Function.executeUserEntryPoint [as runMain] (node:internal/modules/run_main:81:12)
    at node:internal/main/run_main_module:23:47
Emitted 'error' event on Server instance at:
    at emitErrorNT (node:net:1767:8)
    at process.processTicksAndRejections (node:internal/process/task_queues:82:21) {
  code: 'EADDRINUSE',
  errno: -98,
  syscall: 'listen',
  address: '::',
  port: 80
}

Node.js v18.14.2
We can try identifying the application running on that port:

https://dilshankelsen.com/solve-eaddrinuse-address-already-in-use/

lsof -i :<port number>

Result:

COMMAND    PID     USER   FD   TYPE   DEVICE SIZE/OFF NODE NAME
nginx   187760     root    6u  IPv4 14624262      0t0  TCP *:http (LISTEN)
nginx   187760     root    7u  IPv6 14624263      0t0  TCP *:http (LISTEN)
nginx   187761 www-data    6u  IPv4 14624262      0t0  TCP *:http (LISTEN)
nginx   187761 www-data    7u  IPv6 14624263      0t0  TCP *:http (LISTEN)
Let's just try to operate from the same working directory as the video: server. Result: same error. I can kill the process using: kill -9 <PID> But I want to know what exactly is going on before I try killing applications. I can also use the following command to kill ports: npx kill-port 3000 arg2 arg3 ...

https://www.kindacode.com/snippet/node-js-error-listen-eaddrinuse-address-already-in-use/

Obviously, Nginx is using port 80, and another reference is trying to initiate on port 80. So, there must be two independent references telling Nginx to use port 80 as well as telling 'index.js' to use port 80. I don't know what is referencing 'index.js' to cause the conflict. Maybe I need to figure out how to tell Nginx to use the port referenced in 'index.js'.

I did not save the edit to 'index.js': "mongoose.connect('mongodb:<username>:<password>@<host><database>". And I did not change the port listener to 1337.

The 'server/index.js' file was not saved and thus still listening to port 80 when it should be listening to port 1337. I did not save the file because I do not have a password on the database at this time and closed the file without finishing this step. So I go back to this step and continue without a password or username.



Install PM2
Let's setup a PM2 instance. PM2 is a process manager for node which will keep your NodeJS server running if you are using it in a server full environment like ours. We need to install PM2 globally: Success.

$ yarn global add pm2
[pm2.keymetrics.io](https://slimwiki.com/infinitum/pm2-keymetrics-io)

PM2 is a daemon process manager that will help you manage and keep your project online.

The easiest way to start, daemonize, and monitor your application is by using the following command. Just like in Node mon, pm2 does the same thing. But, it starts it in a production way. Which means, it will monitor your processes for crashes and freezes, and allows for restarting or reloading gracefully. There are also nice analytics, this is a bare minimum requirement for a process manager.

$ pm2 start app.js
Or start any other application easily:

$ pm2 start bashscript.sh
$ pm2 start python-app.py --watch
$ pm2 start binary-file -- --port 1520
While we wait for the MongoDB to setup, we can install Nginx.



Install Nginx
"Nginx will be needed to route our website to 'https'. We never want our website to listen to any ports < 1000. All of the ports < 1000 are reserved. You need a 'sudo' permission to open a connection on those ports. So what you will likely want is a reverse proxy like Nginx sitting in front of all the connections, and then it need proxying all of that traffic to your NodeJS application. Why is that helpful? Nginx can manage a few things much more efficiently than Node. For example, static file serving, DS line termination(? couldn't understand him on this one?), and a bunch of (braid?) limiting. Pretty much anything you can do in Nginx will be faster than Node, because Nginx is programmed in C++."

$ apt install nginx
He's pretty sure it runs Nginx upon install but we can verify that with:

$ curl localhost:80
It outputs a generic Nginx 'index' file, so it is running.

Instead of using a command line to verify this, we can see it also on digitalocean. Click on the project's name on the left banner list of options to select your project, it will open a page displaying your resources > next to this droplet you will see your IP address, copy paste that into a browser address bar > the Nginx 'index' file displays.

Next we need to modify the configuration of Nginx.

$ nano /etc/nginx/sites-available/default
All you have to do is add a location block. Comment out and add in the following block. Oh no. Notepad++ only has the project directory viewable in the file tree so I cannot see the file 'default'. I will use nano to edit the file. How do I save with nano? (if you don't have syntax highlighting, enable it using 'alt+4'. If syntax highlighting is still missing, save the file) Press 'ctrl+o' to save the file ('ctrl+0' seems to do nothing). Press 'enter' to save the name of the file. Press 'ctrl+x' to exit. It saved because I reopened the file with nano and the changes persisted. 

#root /var/www/html;
...
location / {
...
    #try_files $uri $uri/ =404;
    proxy_pass http://localhost:1337;/
Not the best or most solid configuration compared to what you would want, but it works. Now restart Nginx: 'sudo service restart nginx'. I will try without sudo since I have not used it once on this project thus far. Result from this and with sudo: 'restart: unrecognized  service'. The last two words are in the wrong order so i'll 'alt+t' to swap cursor word with the previous.

$ sudo service nginx restart
Let's check for restart. Refresh the browser tab with Nginx IP address. Return: 502 Bad Gateway. Success: the Nginx service restarted and is now listening to port 1337. 

At this point the 'App.js' looks a like the original clone in the video. I will paste it here in case I indicated it to be something else. At one point he altered the 'App.js' so much and then renamed it 'Register.js' and moved 'Register.js' into '/client/src/pages'. So, the current 'App.js' is:

//'client/src/App.js'

import React from 'react'
import { BrowserRouter, Route } from 'react-router-dom'
import Login from './pages/Login'
import Register from './pages/register'
import Dashboard from './pages/Dashboard'

const App = () => {
	return (
		<div>
			<BrowserRouter>
				<Route path="/login" exact component={Login} />
				<Route path="/register" exact component={Register} />
				<Route path="/dashboard" exact component={Dashboard} />
			</BrowserRouter>
		</div>
	)
}

export default App
In the 'Register.js', he makes a change to the web address call:

const response = await fetch('http://localhost:1337/api/register', {
becomes:

const response = await fetch('/api/register', {
Now the 'Register.js' will send the login information to the db to allow 'login.js' to work correctly.

Now to configure PM2.



Configure PM2
Navigate to '/server'.

pm2 start index.js
And that is all there is to managing the Nodejs process and restarting it if it goes down.



Custom Domain (22:33)
To be continued