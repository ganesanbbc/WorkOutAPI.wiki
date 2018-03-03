### Gherkin Script

#### About
Gherkin is a Business Readable, Domain Specific Language created especially for behavior descriptions.

#### Gherkin serves two purposes
1. Serving as your project’s documentation & 
2. Automated tests

#### Syntax
Gherkin is a line-oriented language that uses indentation to define a structure.

Structure 
```
Feature: Some terse yet descriptive text of what is desired
  In order to realize a named business value
  As an explicit system actor
  I want to gain some beneficial outcome which furthers the goal

  Scenario: Some determinable business situation
    Given some precondition
      And some other precondition
     When some action by the actor
      And some other action
      And yet another action
     Then some testable outcome is achieved
      And something else we can check happens too
```
