## What is Unit Testing?

You can check for mistakes and prevent them from being seen by users.

It's a software development technique used by many in the coding scene.

It's advised to begin with writing your tests before writing the actual code. It's much harder to anticipate what kind of test you need to write when you've already written all of the code.

## Test runners

The test runner will give you a nice output of all the tests that you have created, so you get "pretty test results".

If a test fails, it won't stop running your code thus it will finish every test you have made.

Because of good unit tests the code will be predictable for your team. 

You can run a test automaticly on each save (kind of like a linter but for the logic of your code)

## Why?

Code feels simple from the start, but it doesn't stay simple.

This is because it keeps growing in more and more cases, therefore it's just too much to keep in your head.

## Examples

[Test] Check if you can get dogs from the MongoDB collection.

Create a folder named "test".
In the test folder you can create two files, test_helper.js and dog_test.js.
Within the test_helper.js we're going to set up a connection with MongoDB, so our dog_test.js can make use of the database.
Next up you can start working on your tests.
Start by describing what the test will be about. For this instance we're going to name it "Dog function test".
```jsx
describe('Dog function test', () ⇒  );
```

Within the describe function you can specify your tests in more detail. Below you can see that the function makeDog is being called to make a new Dog object. It then checks if the values are the same as we just specified, so that there aren't any spelling or logistic mistakes.

```jsx
it('Should create a new dog', () => {

    makeDog().then(dog => {

      assert(dog.email === 'bobby@gmail.com');
      assert(dog.name === 'Bobby');
      assert(dog.description === 'A silly goofball');
      assert(dog.breed === 'Labrador');
      assert(dog.favToy === 'Tennis ball');
      assert(dog.age === '8');
      assert(dog.personality === 'Active');
      assert(dog.matches.length === 0);
      assert(dog.dislikes.length === 0);

    })
    .catch(err => console.log(err));

  });
```
## Frameworks
There are many unit testing frameworks out there. Each framework has different methods on creating unit tests.
I will provide info about a few of them.
### MochaJS
MochaJS is one of the most popular unit testing frameworks out there. It supports unit testing for frontend and backend development.
It uses describe() and it() to define your tests. You can think of "it should do this". You can write that like it('should do this', )
To be able to use the tests you have to create a directory named test. In this directory you can then say for instance app_test.js. Once you run mocha, it'll find all the test files within the test directory.

### Jest
Jest is a popular framework created by Facebook. Because it's created by Facebook it has a big community. It's made with the intention of using it together with a framework like NodeJs, Vue, or React.
Jest uses test() to specify a test. You have to create a file like so: app.test.js, where app.js is your default file.

### AVA
Ava is a minimal unit testing framework. It's different than mocha because it doesn't use describe() functions. It lets you have more freedom in the code that you write.

## Tips!

Log the errors like this "Expected a total of: 808, was: 0".
where 808 is expected outcome and 0 is the outcome of the test.
When using tests like this, you can easily find the errors within your code.