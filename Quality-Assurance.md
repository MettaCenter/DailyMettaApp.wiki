This document covers:
* ways to reduce the number of bugs in the app with the ultimate goal to improve the user experience

The document does not cover:
* non-technical testing of the UX design)
* alpha testing


## Code quality

### Lint

* http://developer.android.com/tools/help/lint.html
* http://tools.android.com/tips/lint

### Running in debug mode
Tracking values (stepping) in sensitive parts of the application using the Android Studio debug mode

### Android Device Monitor

### Logcat errors and warnings
Switch to warnings as the lowest level (errors and wtf will be caught as well)

### Code Reviews
At least two people have looked at the code

## Internal testing
https://developer.android.com/tools/testing/what_to_test.html

https://github.com/MettaCenter/DailyMettaApp/wiki/Testing

### Manual testing


### Auto-testing

Robotium JavaDoc: http://robotium.googlecode.com/svn/doc/index.html


### Stress-testing


#### Robotium
In the best case the tests that we have for manual testing can be run here as well (since Robotium is a GUI test framework)

#### JUnit
Might be interesting to use for database testing. Since Robotium uses JUnit it is easy to mix (but perhaps we should be clear what is what)

## Logging and exception handling
* For the BETA testing we can ask the users to submit error reports
* For the release version we need to add a framework such as one of these:
  * ACRA
  * Crashlytics

Reference: http://stackoverflow.com/questions/32527481/how-to-deal-with-errors-so-they-show-up-in-the-google-play-developer-console

## BETA testing

Target groups: Not determined yet, but probably we want to send the app to people in our Daily Metta email list

Reference: https://github.com/MettaCenter/DailyMettaApp/wiki/Beta-testing


## Appendix A: Known bugs

https://github.com/MettaCenter/DailyMettaApp/blob/master/docs/risks-and-defects.md

