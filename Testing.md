# FHIRCore Testing

FHIRCore unit tests relies on the following libraries:

-  [Mockk](https://mockk.io) - Kotlin test library used for mocking classes, objects and extensions.
- [Robolectric](http://robolectric.org/) - Used to run Android tests inside JVM. Allows for testing UI without having to run the tests on an emulator or actual device
- [Hilt test](https://developer.android.com/training/dependency-injection/hilt-testing) -  For injecting test dependencies.

Code coverage for the various modules are aggregated using [jacoco](https://github.com/jacoco/jacoco) and sent to [codecov](https://app.codecov.io/gh/opensrp/fhircore) for reporting.


## Jetpack Compose test

FHIRCore Jetpack Compose test is integrated to work with `Robolectric` in order to allow us write Android UI unit tests. 
The setup is already done in the `build.gradle` file of the application/library modules. The Compose test dependency added to `build.gradle` file includes a `ComposTestRule` Junit4 rule and an implementation of `AndroidComposeTestRule`. The two rules allow you to set Compose content or access the activity respectively.
d

A typical Compose test comprises of 3 steps:

 1. Declaring `ComposTestRule` or `AndroidComposeTestRule`
 2. Setting Compose content (when using `ComposTestRule`)
 3. Performing assertions/verifications


Example:

```kotlin
// file: app/src/androidTest/java/com/package/MyComposeTest.kt

class MyComposeTest {

    @get:Rule
    val composeTestRule = createComposeRule()
    // use createAndroidComposeRule<YourActivity>() if you need access to an activity

    @Test
    fun MyTest() {
        // Start the app
        composeTestRule.setContent {
            MyAppTheme {
                MainScreen(uiState = fakeUiState, /*...*/)
            }
        }

        composeTestRule.onNodeWithText("Continue").performClick()

        composeTestRule.onNodeWithText("Welcome").assertIsDisplayed()
    }
}
```

### Working with test tags

Test tags are used to access compose UI components. Set the tag by calling `testTag` of the `Modifier` object.

Example:

```kotlin
@Composable
fun Label() {
  Text(   
    text = "Hello World",
    modifier = modifier.testTag("LABEL_TEST_TAG)")
  )
}
```

Use the test tag to perform assertion/verification via the compose rule

```kotlin
     composeRule.onNodeWithTag("LABEL_TEST_TAG").assertExists()
```

### FHIRCore code examples
- [CircularProgressBarKtTest](https://github.com/opensrp/fhircore/blob/main/android/engine/src/test/java/org/smartregister/fhircore/engine/ui/components/CircularProgressBarKtTest.kt)
- [DotKtTest](https://github.com/opensrp/fhircore/blob/main/android/engine/src/test/java/org/smartregister/fhircore/engine/ui/components/DotKtTest.kt)
- [LoginScreenTest](https://github.com/opensrp/fhircore/blob/main/android/engine/src/test/java/org/smartregister/fhircore/engine/ui/components/LoginScreenTest.kt)
- [PaginatedRegisterViewsKtTest](https://github.com/opensrp/fhircore/blob/main/android/engine/src/test/java/org/smartregister/fhircore/engine/ui/components/PaginatedRegisterViewsKtTest.kt)



### Resources
- [Testing Compose layout](https://developer.android.com/jetpack/compose/testing)
- [Jetpack testing APIs](https://developer.android.com/jetpack/compose/testing#testing-apis)
- [Jetpack Compose testing cheatsheet](https://developer.android.com/jetpack/compose/testing-cheatsheet)


## Hilt test

FHIRCore uses Hilt for dependency injection. Hilt injects to test classes dependencies as it would in production. Again, the setup for this is already done for the modules. It is important to note that Hilt is not necessary for unit tests, since when testing a class that uses constructor injection, you do not need Hilt to instantiate the class. You can directly call a class constructor by passing in fake or mock dependencies, just as you would if the constructor weren't annotated.

There are scenarios however that would require hilt dependency injection to avoid a situation of having to mock all the behaviors of an object.

A typical Hilt test involves 3 steps:

1. Declaring the `HiltAndroidRule` (Should be the first rule to be executed)
2. Injection dependencies (done before running each test)
3. Performing assertions/verifications

Example:

```kotlin

@HiltAndroidTest
@Config(application = HiltTestApplication::class)
class MyHiltTest {

  @get:Rule(order = 0) val hiltRule = HiltAndroidRule(this)

  @Inject lateinit var someDependency: SomeDependency

  @Before
  fun setUp() {
    hiltRule.inject()
  }
}
```

> **NOTE**: Use the @BindValue annotation to easily bind fields in your test into the Hilt dependency graph.

### FHIRCore code examples

- [LoginActivityTest](https://github.com/opensrp/fhircore/blob/main/android/engine/src/test/java/org/smartregister/fhircore/engine/ui/login/LoginActivityTest.kt)
- [UserProfileFragmentTest](https://github.com/opensrp/fhircore/blob/main/android/engine/src/test/java/org/smartregister/fhircore/engine/ui/userprofile/UserProfileFragmentTest.kt)
- [BaseRegisterActivityTest](https://github.com/opensrp/fhircore/blob/main/android/engine/src/test/java/org/smartregister/fhircore/engine/ui/register/BaseRegisterActivityTest.kt)


### Resources

- [Hilt testing guide](https://developer.android.com/training/dependency-injection/hilt-testing)
- [Dagger - Hilt](https://dagger.dev/hilt/)
- [Dagger Hilt testing Documentation](https://dagger.dev/hilt/testing)

## Troubleshooting common issues

1. When working with more than one JUNIT Rule always ensure that `HiltAndroidRule` is executed first by explicitly spefying the order. By default the order is -1 and lower numbers are given more precedence. See example below:

```kotlin 
  @get:Rule(order = 0) val hiltRule = HiltAndroidRule(this)

  @get:Rule(order = 1)
  val activityScenarioRule = ActivityScenarioRule(HiltActivityForTest::class.java)

  @get:Rule(order = 2) val instantTaskExecutorRule = InstantTaskExecutorRule()
```

> NOTE: Junit rule order  will only work for versions 4.13 and above

2. Remember to annotate `Hilt` tests with `@HiltAndroidTest` annotation. 
3. Hilt injects dependencies as it would in production code thus ensure that you configure a test runner for the tests. For instance, when adding tests for the engine module your test class should extend either  [RobolectricTest](https://github.com/opensrp/fhircore/blob/main/android/engine/src/test/java/org/smartregister/fhircore/engine/robolectric/RobolectricTest.kt) or [ActivityRobolectricTest](https://github.com/opensrp/fhircore/blob/main/android/engine/src/test/java/org/smartregister/fhircore/engine/robolectric/ActivityRobolectricTest.kt). Alternatively annotate your test with `@RunWith(FhircoreTestRunner::class)`