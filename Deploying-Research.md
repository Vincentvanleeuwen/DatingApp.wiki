# Deploying 
Deployment is moving a website from a local environment to live servers. There are manny different ways of doing this. During this research we'll be looking at deploying using a commercial hosting service. We'll be focussing on two hosting services: `Glitch` and `Heroku`.
<br/>

## Glitch
Glitch is a code editor in the browser where you can use many different code languages. To use Glitch as an hosting service you need to import your code and run it in Glitch. 

![glitch](https://user-images.githubusercontent.com/59770136/85292152-c5390380-b49b-11ea-8268-39584be56e77.png)

### Pros and Cons
### Pros
- \+  It's free to use
- \+  You can use it with a team
- \+  You can import code from Github

### Cons
-  \- Glitch doesn't automatically update based on updates done on Github. You need to change code on Glitch manually.
- \- App goes offline when no users visit the site. 
<br/>


## Heroku
Heroku is a cloud platform that lets companies build, deliver, monitor and scale apps. There is a limited free option that we will be looking at.

![heroku](https://user-images.githubusercontent.com/59770136/85292162-c8cc8a80-b49b-11ea-97e9-ad18eda6b5e2.png)

### Pros and Cons
### Pros
- \+  Heroku has it's own CLI. So you can push updates to Heroku from the terminal so that the code stays up to date with Github.
- \+ You can view errors in the terminal, and make debugging easier.
- \+ Makes connecting to Heroku very easy.
- \+ Heroku has it's own databases. These go from free databases for demo's too databases that const $8.500 per month, and many different prices in between.

### Cons
-  \- You can use it only with one person
- \- The free option is limited. It's only online for 30 min, and after that it needs to reboot. That takes quite a while
<br/>

## Using the hosting service
I chose to work with Heroku. I primarily did this because I liked that Heroku uses a CLI. This makes it easier to update the content of the app on Heroku and gives a clear message when there is an error. I also preferred Heroku because it very beginner friendly, even though it uses CLI.

### How to use
1. Make an account on Heroku
2. Install Heroku (Mac): `$brew tap heroku/brew && brew install heroku`
3. Login: `$heroku login` (opens login on browser)
4. Create new app by clicking the "New" button
5. Add heroku remote: `$heroku git:remote -a app-play-date`
6. Push application: `$git push heroku master`



