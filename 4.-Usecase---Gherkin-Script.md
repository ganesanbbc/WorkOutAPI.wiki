### Gherkin Script

#### About
Gherkin is a Business Readable, Domain Specific Language created especially for behavior descriptions.

#### Gherkin serves two purposes
1. Serving as your project’s documentation & 
2. Automated tests

#### Syntax
Gherkin is a line-oriented language that uses indentation to define a structure.
Every *.feature file conventionally consists of a single feature.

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

#### The main keywords In Gherkin are:
- Feature
- Scenario
- Given, When, Then, And, But (Steps)
- Background
- Scenario outline

##### Feature
A feature has a description that provides the context. 
A feature contains one or many scenarios that describe its behaviors.

##### Scenario
The scenario is one of the core Gherkin structures. Every scenario starts with the Scenario: keyword (or localized one), followed by an optional scenario title. Each feature can have one or more scenarios, and every scenario consists of one or more steps, which must start with one of the keywords Given, When, Then, But or And.

##### Given, When, Then, And, But (Steps)

###### Given  
The purpose of Given steps is to put the system in a known state before the user (or external system) starts interacting with the system (in the When steps). Avoid talking about user interaction in givens. If you have worked with use cases, givens are your preconditions.

###### When
The purpose of When steps is to describe the key action the user performs 

###### Then
The purpose of Then steps is to observe outcomes. The observations should be related to the business value/benefit in your feature description. The observations should inspect the output of the system (a report, user interface, message, command output) and not something deeply buried inside it (that has no business value and is instead part of the implementation).

Verify that something related to the Given+When is (or is not) in the output
Check that some external system has received the expected message (was an email with specific content successfully sent?)

##### Background
Backgrounds allow you to add some context to all scenarios in a single feature. A Background is like an untitled scenario, containing a number of steps. The difference is when it is run: the background is run before each of your scenarios but after your BeforeScenario hooks.

##### Scenario outlines
Copying and pasting scenarios to use different values can quickly become tedious and repetitive
```
Scenario: Eat 5 out of 12
  Given there are 12 cucumbers
  When I eat 5 cucumbers
  Then I should have 7 cucumbers

Scenario: Eat 5 out of 20
  Given there are 20 cucumbers
  When I eat 5 cucumbers
  Then I should have 15 cucumbers
```

Scenario Outlines allow us to more concisely express these examples through the use of a template with placeholders:

```
Scenario Outline: Eating
  Given there are <start> cucumbers
  When I eat <eat> cucumbers
  Then I should have <left> cucumbers

  Examples:
    | start | eat | left |
    |  12   |  5  |  7   |
    |  20   |  5  |  15  |
```


### Reference
https://github.com/cucumber/cucumber/wiki/Gherkin
http://docs.behat.org/en/v2.5/guides/1.gherkin.html#features
