# Introduction

This section outlines the current naming conventions to be used as part
of the HMLR implementation of the [Page Object Model (POM)][1]

This is not intended to be an exhaustive list of names, but set out the rules
we have agreed. It will show examples of the most common things.
The [ruby style guide](https://rubystyle.guide/#naming-conventions) will provide further information. 

Use `Snakecase` for symbols, methods and variables, files and directories.
e.g. `my_really_long_variable`, `visit_portal_homepage`

Use `CamelCase` for classes and modules.
e.g. `class Some_Class`

## Naming rules

1. Variables will be in the format: `{meaningful_name}_{selector}` 
e.g. `submit_button`

2. Method names will be in the format: `{action}({parameters})`
e.g. `sign_in(username, password)`

3. Method names should describe the action as the user would see it from the UI.
e.g. `log_in(username, password)` if that's the wording that is used.

4. Use [Capybara][2] / Ruby action names for simple functions.

### Rule 1: Selectors
The list should contain the main elements you will when writing tests.
Its based off the [GDS Components][3] and [Capaybara reference][2]

| Element               | Suffix         | Comment                       |
|-----------------------|----------------|-------------------------------|
| URL                   | _url           |                               |
| Header                | _header        | CSS H1                        |
| Button                | _button        |                               |
| Text field            | _field         |                               |
| Link                  | _link          |                               |
| Dropdown              | _dropdown      |                               |
| Radio button          | _radio         |                               |
| Checkbox              | _checkbox      |                               |
| Error Message         | _error_msg     | GDS Inline Error message      |
| Error Message Summary | _error_sum     | GDS Summary of Errors message |
| Accordion menu        | _accordion     | GDS Accordion Menu            |

### Rule 2: Method name format
```ruby
# Function named correctly, and using named parameters
def log_in(username:, password:)
  # fill_in(id of field, with: text to go in the field)
  fill_in('username', with:username)
  fill_in('password', with:password)
  click_button('submit')
end

log_in('user1','password123')
$ArgumentError returned
```

### Rule 3: Log in to portal
[portal_login_screenshot](portal_login.png)

```ruby
def log_in(username, password)
  # fill_in(id of field, with: text to go in the field)
  fill_in('username', with:username)
  fill_in('password', with:password)
  click_button('submit')
end

# Call the function:
log_in('user1','password123')
```
In this example we apply Rule 3, to describe the action the user would see, in this case log in.
Rather than using something similar in its intent, e.g `sign_in`, `log_on`, etc.

Note:
Rule 4 isn't applicable in this case because it is superseded by Rule 3, 
as the function is not simple enough for Rule 3 to make sense in this context. 

### Rule 4: open a web page
This example looks at the situation where we have a small function to name. 
Applies mostly to wrapper methods used to ensure a consistent approach.

When trying to get to a web page, we could use; visit, navigate, open, view, navigate_to, etc.
In these situations the name should give some insight into which call is being used inside the method.

First try
```ruby
# Not bad
def open_page(page)
  visit(page)
end
```
This function opens up a web page passed in as the `page` parameter, using the Capybara `visit` function.

Second attempt:
```ruby
# Much better
def visit(page)
  visit(page)
end
```
This function visits web page passed in as the `page` parameter, using the Capybara `visit` function.
The function gives insight into Capybara command used.


### Feedback
If you have any questions, or would like selectors added to the list, please get in touch.

[1]: https://martinfowler.com/bliki/PageObject.html
[2]: https://github.com/teamcapybara/capybara
[3]: https://design-system.service.gov.uk/components