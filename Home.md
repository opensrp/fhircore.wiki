# Setup

## Android Studio

Use Android Studio 4.2+.
 
## Kotlin style

If you would like Android Studio to help format your code, follow these steps to set up your Android Studio:

1. Install and configure the [ktfmt plugin](https://github.com/facebookincubator/ktfmt) in Android Studio by following these steps:
    1. Go to Android Studio's `Settings` (or `Preferences`), select the `Plugins` category, click the `Marketplace` tab, search for the `ktfmt` plugin, and click the `Install` button
    1. In Android Studio's `Settings` (or `Preferences`), go to `Editor` → `ktfmt Settings`, tick `Enable ktfmt`, change the `Code style` to `Google (Internal)`, and click `OK`
1. Indent 2 spaces. In Android Studio's `Settings` (or `Preferences`), go to `Editor` → `Code Style` → `Kotlin` → `Tabs and Indents`, set `Tab size`, `Indent` and `Continuation indent` to `2`, and click `OK`.
1. Use single name import sorted lexigraphically. In Android Studio's `Settings` (or `Preferences`), go to `Editor` → `Code Style` → `Kotlin` → `Imports`, in `Top-level Symbols` and `Java statics and Enum Members` sections select `Use single name import` option, remove all the rules in `Packages to Use Imports with '*'` and `Import Layout` sections and click `OK`.

Now you can go to `Code` → `Reformat code`, or press `Ctrl+Alt+L` (`⌘+⌥+L` for Mac) to automatically format code in Android Studio.

Note that you don't have to do any of these. You could rely on spotless to format any code you want to push. For details see below.

# Development

## Naming Conventions

- When using abbreviations in CamelCase, keep the first letter capitalized and lowercase the remaining letters. For example
    - A "BMI Thresholds" variable name must be written as `bmiThresholds`
    - An "ANC Patient Repository" class name must be written as `AncPatientRespository`

## Branch Naming

Create a new branch using the following naming convention:

```
issue-number-feature-name
```

For example:

```
238-fix-login-page-styling
```

# Testing

## Unit Tests

### Naming Conventions

We follow the following naming convention for our test cases:
```
<methodName><ConditionUnderTest><ExpectedBehavior>
```

**Example:** for a sample method: 
```kotlin
fun isNumberEven(value:Int):Bool{
```

Sample test case:

```
isNumberEvenWithParameterFiveShouldReturnFalse
```

## Spotless
We use Spotless to maintain the Java/Kotlin coding style in the codebase. Run the following command to check the codebase:

```
./gradlew spotlessCheck
```

and run the following command to apply fixes to the violations:

```
./gradlew spotlessApply
```

# Code Reviews

PRs can only be merged if all of the following requirements are met:
* Require approval from at-least one reviewer 
* Require all checks in the PR templates to be completed
* Require status checks to pass before merging
* Require branches to be up to date before merging

# Releases

As part of integrating Continuous Delivery(CD) into the development lifecycle, CI has been set up to trigger release APK generation. The configuration requires the tag to have a prefix in the format `v[0-9]+.[0-9]+.[0-9]+[0-9a-zA-Z.-]+`

Thus the following are all valid tags that will trigger the generation of a release APK 
> - v1.2.0
> - v1.2.0-alpha
> - v1.2.0-g6pd-beta
> - v1.2.0-quest-rc1

**Note:** e.g. when creating a tag for the _quest version 1.2.0_, use the command:  <br/><br/> `git tag -a v1.2.0-quest -s  && git push origin v1.2.0-quest` <br/><br/> When you run the command, you will be prompted to _add a message_. The message should be of the format: 

|    Template   |   Sample    |
|------ |------ |
| <pre> TITLE <br/> - Release note 1<br/> - Release note 2</pre> | <pre> BETA RELEASE <br/> - Adds Login by PIN functionality <br/> - Fixes sync bug causing crash on install </pre> |

**Note:** For convention, the TITLE should be _Capitalized_.

## Deleting a tag
Sometimes you may want to delete a tag e.g. if you push an incorrect tag, need to update the tag message e.t.c <br/>
To achieve this in the case of deleting the v1.2.0-quest tag run the command: <br/><br/> `git push --delete origin v1.2.0-quest && git tag --delete v1.2.0-quest`

**NB:** Check out the [README.md](https://github.com/opensrp/fhircore/tree/main/android#keystore-credentials) documentation on _How to set up your Keystore_

