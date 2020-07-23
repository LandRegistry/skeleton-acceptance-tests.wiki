# Page Object Model Introduction
The Page Object Model (POM) is a commonly used design pattern, which helps us keep information related to our web pages in one place,
rather than duplicated throughout our test suites.

Our tests will interact with these models as black boxes, without really caring about the internals that much.
For example, if a test wants to call a `Login` function, and it knows it needs to provide a username and password, then with this approach
it doesn't really care what needs to happen in order to login, only that is has to make a method call with some data.

Martin Fowler has written an excellent [blog post](https://martinfowler.com/bliki/PageObject.html) on the topic, which we highly recommend you read.

## Some key concepts

### Rule of thumb
>"The basic rule of thumb for a page object is that it should allow a software client to do anything and see anything that a human can” Martin Fowler

On a page all groups of functionality are potential Page Models.
These Models group significant parts of the page together.

These don’t need to all be created, up front. Create what you need, and refactor as you go.
Similarly we don't need to have multiple sections contained inside 1 model.

### Objects
>"these objects shouldn’t be built for each page, but rather for the significant elements on a page" Martin Fowler

Our tests refer to these objects, and their functions, not the page elements directly.
Any changes to the Page, or how to Login, can be fixed in one place.

### Encapsulation
> “Page objects are a classic example of encapsulation - they hide the details of the UI structure from other component (our tests)” Martin Fowler


Multiple tests refer to the one object.
This will be in one place and capture all the relevant things as part of that model.
The model hides the detail away from the tests.

So if for example the selectors for the fields change, our tests don't reference those directly, they call the `login` function.  
When we update the references in the model, those tests are largely unaffected by the change.



