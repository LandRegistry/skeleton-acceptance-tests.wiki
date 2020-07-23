# LR Page Object Model (POM) Coding Standards

## Page Object Model Principles:
These are the General principals we follow, with some specific exceptions explained in more detail.
These rules will be revisited and reviewed. Teams or individuals, who have suggestions should do,
as this is an evolving standard.

1. Page Object Models do **NOT** contain test data
2. Test assertions occur in step definitions **NOT** Page Object Models
3. Page Object Models do **NOT** inherit from other Page Object Models
4. Page Object Models do **NOT** create other Page Object Models
5. Reuse Page Object Model objects when shared between different step definitions
6. Implement the common Page Object Model methods: `visit`, `displayed?`
7. Use modules for common UI elements shared between multiple Page Object Models

## 1. Page Object Models do **NOT** contain test data

Test data should be controlled by the tests. 
The Page Object Model is a representation of the UI only and may be shared between multiple tests or even different projects.

### Don't: Hard code test data into your Page Object Models.

```ruby
def fill_in_answer
  fill_in @text_field_id, with: 'Yes please!'
end

def check_likes
  check 'Cucumber', visible: false
end

def upload_file(file)
  attach_file('file.txt', file)
end
```

### Do: Make your model flexible and allow test data to be passed in.
```ruby
def fill_in_answer(answer)
  fill_in @text_field_id, with: answer
end

def check_likes(likes)
  check likes, visible: false
end

def upload_file(file)
  attach_file(@file_upload_id, file)
end
```
## 2. Test assertions occur in step definitions **NOT** Page Object Models

The Page Object Model is a representation of the page to assist tests, not to contain tests. 
This allows the models to be re-usable across different tests and different projects.

> Page objects are commonly used for testing, but should not make assertions themselves. Their responsibility is to provide access to the state of the underlying page. It's up to test clients to carry out the assertion logic. [Martin Fowler](https://martinfowler.com/bliki/PageObject.html)

There is **one** (and only one) exception to the rule, each Page Object Model contains a `displayed?` method which asserts that the page is actually displayed to the user.

### Don't: Have test assertions (e.g. 'expect') within your Page Object Model
```ruby
class StartPage < GenericPage
  def content_check
    expect(page).to have_content('Some text I care about')
  end
end
```

### Do: Assert within your step definition.
```ruby
Then('the expected content for the start page is displayed') do
  # Call the 'disclaimer?' method from the 'Disclaimer' module
  @start_page.disclaimer?

  # Page content checks
  expect(page).to have_content(@start_page.title)
end
```

### The `displayed?` function is the exception to the rule
```ruby
class StartPage < GenericPage
  @url = "#{AUTOMATION_TRAINING_UI}/index"

  def displayed?
    expect(current_url).to eq @url
    self
  end
end
```
## 3. Page Object Models do **NOT** inherit from other Page Object Models
To avoid complicated levels of inheritance, page object models should only inherit from `GenericPage` (which includes shared libraries).
Modules should be used for reusable code components. These can be added into the appropriate models.
This allows us to use [Ruby mixins](https://ruby-doc.com/docs/ProgrammingRuby/html/tut_modules.html)

### Don't: Have page objects inherit from other page objects
```ruby
class ExampleFormValidationPage < ExampleFormPage
  ...
end
```

### Do: Use models inheriting from` GenericPage`
```ruby
class StartPage < GenericPage
  include Disclaimer
```
## 4. Page Object Models do **NOT** create other Page Object Models
In some implementations of Page Object Model, it is common for page objects to create other page objects and return this back to the test.
For example, the Login Page after successfully logging in would create a new copy of the `Homepage` object and return this to the test.
However, it has been decided generally **NOT** to follow this pattern for two reasons:

  1. This builds business logic into the Page Object Models. The `Login` page must know that after a successful login the user is taken to the `Homepage`.  The test script (not the page objects) should know which page is expected next and this does not need to be duplicated in the page objects.
  2. Simplicity; page objects creating other page objects creates a secondary level of abstraction which hides navigation between pages. Having the test script control page navigation forces the tests to clearly describe which page is displayed.

### Don't: Create a new page object within a page object
```ruby
class CheckDetailsPage
...
    def click_submit_button
      click_button(@submit_button_text)
      ExampleFormValidationPage.new
    end
end
```
### complete_x_page function (Experimental POM Method)
They are many ways of controlling page navigation in your tests. 
Our preference is for that logic to live in the step definitions, or some other page helper.

An exception to this general rule is when using the `complete_x_page` function within a class.
This class should perform the basic actions to complete the page, and return the next model.

This is used to navigate through pages as part of your test without needing large Features.
It was presented by the DRS (Digital Registration Service) team, as an approach they use is in their team.
We liked how it facilitates readable chaining of commands to flow through your application. 
```ruby
When('I complete the flow as a Inexperienced user') do
  @current_user = InexperiencedUser.new

  start_page = StartPage.new.visit.displayed?
  @check_answers_page = start_page.complete_start_page
                                  .complete_skeleton_page(@current_user.skeleton)
                                  .complete_service_page(@current_user.service)
                                  .complete_address_page(@current_user.address)
                                  .complete_checkbox_page(@current_user.checkbox)
                                  .complete_file_upload_page(@current_user.file)
end
```
The test (step definition) still controls the test data, and what sequence of pages are visited.
Other approaches are welcome.
## 5. Reuse Page Object Model objects when shared between different step definitions
**Explanation:**

Where references to a page object is shared between multiple steps (and it makes sense to do so), a shared reference to the page object should be used so that step definitions do not need to repeatably initialise new page objects.
If the page object is only accessed in one step, you can use a single reference instead.

Example:

The following scenario shares a reference to the `StartPage` between 2 steps (Given, When).
```ruby
  Scenario: Navigate to the skeleton page from start page
    Given I visit the start page
    When I click the start now button
    Then the skeleton page is displayed
```

However, the `Then`; step is referencing a different Page Object Model `SkeletonPage` which is not shared between steps 
and thus initialises a new copy of the `SkeletonPage` model within the `Then` step definition:
```ruby
Then('the skeleton page is displayed') do
  SkeletonPage.new.displayed?
end
```

### Do: Reuse use page objects between step definitions by using `@` e.g. `@example_form`.
```ruby
Given('I visit the start page') do
  @start_page = StartPage.new.visit.displayed?
end

When('I click the start now button') do
  @start_page.click_start_now_button
end
```
## 6. Implement the common Page Object Model methods
 Models will implement the `visit`, `displayed?` methods as standard.
 They will return `self` so that they can be chained.
 The specifics of what they check, or how they navigate should be tailored to your project.
 
 Depending on the teams approach to page navigation, you may wish to implement
 the `complete_x_page` function too.
 ```ruby
  def visit
    # Call function that sets up data and session info behind the scenes
    page_i_want = do_some_session_magic('lastpage')
    
    visit(page_i_want)
    self
  end

  # Checks for CSS instead of a URL
  # Could use also use text etc.
  def displayed?
    expect(page).to have_css('.button')
    self
  end
 ```
## 7. Use modules for common UI elements shared between multiple Page Object Model
While complex chains of inheritance are not allowed, the use of Modules, allows us to
include reusable code elements in our models. An example of this would be a page header.
Rather than copy and paste this into each model, we create a `module` for the header, 
and `include` this in the models as required.

### Do: Use modules to reuse code.
```ruby
require_relative('components/disclaimer')
class StartPage < GenericPage
  include Disclaimer
```

## Acknowledgments
A lot of people have shared views and experience as part of this work.
All of that work and feedback is greatly appreciated.
This will be an evolving standard, that will change and grow as we experience new projects, and technologies.

Special thanks for reviews and feeding into this standard:
- Workflow team (early trials and adoption)
- Digital Registration Service team (review and suggestions)
- Paul Sweeting (core member)