Welcome to the twilio-video-chat wiki!

This is the shorthand version of https://www.twilio.com/blog/build-video-chat-application-python-javascript-twilio-programmable-video
by Miguel Grinberg. Grinberg has a repo you can use to check your set-up. You should install ngrok using homebrew prior to starting. (For more on ngrok see https://www.twilio.com/blog/2015/09/6-awesome-reasons-to-use-ngrok-when-testing-webhooks.html)

Open the Twilio Console, go to ... then to Programmable Chat then to Tools and API and click on + to add a new API key and make sure you copy the SID and secret codes.

```sh

vagrant $ mkdir twilio-video-chat

vagrant $ virtualenv env

vagrant $ source env/bin/activate

(env) $ touch .env

(env) $ echo "export TWILIO_ACCOUNT_SID='YourSIDHereFromTwilioConsole'" > .env

(env) $ echo "export TWILIO_API_KEY_SID='YourAPIKeyHerefromTwilioConsole'" >> .env

(env) $ echo "export TWILIO_API_KEY_SECRET='YourSecretChatAPIHereFromTwilioConsole'">> .env

(env) $ touch .gitignore

(env) $ echo .env > .gitignore

(env) $ pip install twilio flask python-dotenv

(env) $ touch app.py

(env) $ mkdir static

(env) $ cd static

(env) $ touch styles.css

(env) $ touch app.js

(env) $ cd ../

(env) $ nano app.py

# Edit to needs, ctrl-x to exit and enter Y at prompt.

(env) $ cd static

(env) $ nano styles.css

(env) $ nano app.js

(env) $ git init

(env) $ git add app.py static templates

(env) $ git commit -a -m "initial commit"

(env) $ git remote add origin YourGitHubRepositoryURLHere

(env) $ git push origin master

enter your username and password

(env) $ cd ../

(env) $ python app.py
```

In second terminal, provided you signed up for and installed ngrok using homebrew:

```sh

Terminal $ ngrok http 5000
```

Use public URL with https:// to connect from other devices.

Make sure you are using the secure http version, that is https:// not http://

Note that if you are using ngrok's free service, the session will expire after approx. 8 hours. CTRL-C then arrow up in the terminal to get a new public https.

Sources of "free" cameras - old cell phones or kindles that are connected to your wifi.

Practical uses - limited time monitoring of a space, connecting with family over public wifi hotspots without them signing up for or signing into other services.

Twilio provides a $15 start-up credit. Check your billing for different tests to estimate use cost.


