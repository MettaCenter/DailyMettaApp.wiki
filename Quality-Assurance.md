Please note: User feature tesing is not covered in this document, it only covers the quality of the application, the goal is to reduce the number of errors that the user runs into


## Code quality

### Running in debug mode
Tracking values (stepping) in sensitive parts of the application using the Android Studio debug mode

### Code Reviews
At least two people have looked at the code

## Manual testing

## Auto-testing

### Robotium
In the best case the tests that we have for manual testing can be run here as well (since Robotium is a GUI test framework)

### JUnit
Might be interesting to use for database testing. Since Robotium uses JUnit it is easy to mix (but perhaps we should be clear what is what)

## Logging and exception handling
* For the BETA testing we can ask the users to submit error reports
* For the release version we need to add a framework such as one of these:
  * ACRA
  * Crashlytics

Reference: http://stackoverflow.com/questions/32527481/how-to-deal-with-errors-so-they-show-up-in-the-google-play-developer-console

## BETA testing

