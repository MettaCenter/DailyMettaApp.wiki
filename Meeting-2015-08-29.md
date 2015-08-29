Document overview: We're using a single document for the agenda and then add comments after the meeting in *italics*

Present at the meeting: **

Secretary: **

***

### Requirements

Here are the req spec for reference:
https://github.com/MettaCenter/DailyMettaApp/blob/master/docs/requirements-specification.md

What about these features, **do we want the design to make considerations for them** or even **add them**?
* favorites
* categories from the web
* notifications

Stephanie: Can we go through the specification together?

Article sharing: Do we want to use standard sharing? This will allow the user to choose herself and seems to be the most common way to implement things


### UX Design (and presentation for Michael/Stephanie)

This is what the app looks like now:
https://drive.google.com/open?id=0B7YlEmQ9ps_nUS1tcVdGc1FpM0U

If you have an Android phone you can install it:
https://github.com/MettaCenter/DailyMettaApp/blob/master/docs/app-installation.md

**Tord will talk with Eliane on Monday**, any questions for her?

This is the first draft version from Eliane:
![150806_ux-design_gerbel](https://cloud.githubusercontent.com/assets/10245688/9150477/81322ac8-3dda-11e5-8d22-67068326f720.png)

Questions for this group:
* Do we want to have the Metta Center transparent wheel icon in the upper left?
* Text-search: Opinions, feedback?


### Tech architecture

Reference: https://github.com/MettaCenter/DailyMettaApp/blob/master/docs/metta-atom-2015-06-12.xml

#### Graphical overview

![](https://github.com/MettaCenter/DailyMettaApp/blob/master/docs/_img/tech_architecture.png)

#### Auto-test (Robotium)

Reference: Auto-test for KindMind
https://bitbucket.org/sunyata_/testkindmind/src/94397085ead9/src/com/sunyata/kindmind/test/?at=master


### Organization
[Waffle board](https://waffle.io/MettaCenter/DailyMettaApp)

#### Emily working on the design?

#### Going round the table

##### Tord
* Changed from XmlPullParser to the SAX parser
* Re-written the code deailing with time and time zones
* Worked on the front-end


### Android questions and crash course

#### Crash course
* Intents
* Activity lifecycle
* XML for "view" in Android
* Generated code "R.java"
* Contentprovider

#### Questions

***
