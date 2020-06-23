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
5. Add Heroku remote: `$heroku git:remote -a app-play-date`
6. Add `const port = process.env.PORT || 4000;` to your app.js to listen to the right port instead of the local port
7. Push changes to `master branch`
8. Push application: `$git push heroku master`
9. Add the .env info to the App Config on the Heroku website
10. Your application is hosted on Heroku!

![hosted](https://user-images.githubusercontent.com/59770136/85318524-6df95a00-b4c0-11ea-8561-bb61206e7847.png)
<br/>

I had some trouble when I tried visiting the link of our hosted application. Luckily you can view te error that Heroku has in the terminal. It turned out that Heroku was listening to port 4000. I had misplaced the order of the port like this `const port = 4000 || process.env.PORT;`. So this wil listen to 4000 before it tries the .env PORT. When I switched the values with each other the website worked.

### URL
http://app-play-date.herokuapp.com/

### Bronnen
The Coding Train. (2019, 28 juni). 3.5 Web Application Deployment (Glitch and Heroku) - Working with Data and APIs in JavaScript [Videobestand]. Geraadpleegd van https://www.youtube.com/watch?v=Rz886HkV1j4&list=PLRqwX-V7Uu6YxDKpFzf_2D84p0cyk4T7X&index=2

Heroku. (2020, 15 juni). The Heroku CLI | Heroku Dev Center. Geraadpleegd op 22 juni 2020, van https://devcenter.heroku.com/articles/heroku-cli

Glitch. (z.d.). Glitch: The friendly community where everyone builds the web. Geraadpleegd op 22 juni 2020, van https://glitch.com/



