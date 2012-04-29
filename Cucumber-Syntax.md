The following is a list of supported Cucumber syntactical elements with an example Cucumber Feature file. The Cucumber syntax is defined in a [Xtext DSL](https://github.com/rlogiacco/bdd-eclipse/blob/master/org.rlogiacco.eclipse.cucumber/src/org/rlogiacco/eclipse/cucumber/CucumberDSL.xtext) file.
The following is an example of a valid Cucumber file:
```@team3
Feature: Addition
  In order to avoid silly mistakes
  As a math idiot 
  I want to be told the sum of two numbers

  @release1
  Scenario Outline: Add two numbers
    Given I have entered <input_1> into the calculator
    And I have entered <input_2> into the calculator
    When I press <button>
    Then the result should be <output> on the screen

  Examples: sample data
    | input_1 | input_2 | button | output |
    | 20      | 30      | add    | 50     |
    | 2       | 5       | add    | 7      |
    | 0       | 40      | add    | 40     |

  @release1 @regression
  Scenario: Regular numbers
    Given I have entered 3 into the calculator
    And I have entered 2 into the calculator
    And I press divide
    Then the result should be 1.5 on the screen
```

## Feature ([read more](https://github.com/cucumber/cucumber/wiki/Feature-Introduction))
A feature can optionally have `Tag`s, is defined by a mandatory _**Feature:**_ string followed by a `title`, can have a multiline `description`, an optional `Background` and one or more `Scenario` or `Scenario Outline`.

## Background ([read more](https://github.com/cucumber/cucumber/wiki/Background))
A background is defined by a mandatory _**Background:**_ string followed by a `title` and can have a multiline `description`.

## Scenario ([read more](https://github.com/cucumber/cucumber/wiki/Feature-Introduction))
A scenario is defined by optional `Tag`s, a mandatory _**Scenario:**_ string followed by a `title`, an optional multiline `description` and one or more `Step`s.

## Scenario outlines ([read more](https://github.com/cucumber/cucumber/wiki/Scenario-outlines))
A scenario outline is defined by an optional `Tag`s, a mandatory  _**Scenario Outline:**_ string followed by a `title`, , an optional multiline `description`, one or more `Step`s and one or more `Example`s.

## Step ([read more](https://github.com/cucumber/cucumber/wiki/Step-Definitions))
A step is defined by a mandatory  _**Given**_, _**When**_, _**Then**_, _**And**_ or _**But**_ string followed by a step `definition` and can optionally have an associated `Table`

## Example ([read more](https://github.com/cucumber/cucumber/wiki/Scenario-outlines))
An example is defined by a mandatory  _**Examples:**_ string followed by a multiline `description` and an optional sequence of `Table`s.

## Table ([read more](https://github.com/cucumber/cucumber/wiki/Multiline-Step-Arguments))
A table is defined by a sequence of rows where each cell row is delimited by a pipe `|` char, like
```
    | input_1 | input_2 | button | output |
    | 20      | 30      | add    | 50     |
    | 2       | 5       | add    | 7      |
    | 0       | 40      | add    | 40     |
```

## Tag ([read more](https://github.com/cucumber/cucumber/wiki/Tags))
Tags can be used before `Feature`s, `Scenario`s or `Scenario outline`s and are defined by the at `@` char followed by a string: Multiple tags can be space or line separated.

## Comments
Each line starting with the hash `#` char will be considered a comment and will be ignored by the parser.