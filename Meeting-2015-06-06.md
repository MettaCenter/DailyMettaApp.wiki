Present at the meeting: Sky, Prashanth, Tord

Secretary: Tord

### Tech architecture

#### Reading from the server
We'll use Atom RSS (which is standard in WP) for transferring articles from the server to the Android unit

#### Writing to the server
If we need to write in the future, we can use a RESTful interface with standard POST


### Project planning/overview
We are now almost done with the req. spec. and am working on the graphical design, and now also the tech architecture

#### Suggested way to proceed
A rough outline of the road ahead:

1. Playing around with Atom, downloading articles
2. Creating a core prototype with the core features (but not much else)
3. Testing, publishing
4. Asking users which additional features they want to see
5. Extending in phases

Also see the project overview page here: https://github.com/MettaCenter/DailyMettaApp/wiki


### Features

#### Core
* Downloading articles to the Android phone
* Giving notifications once a new article has arrived

#### Additional
One feature for the future that we talked about was the ability to mark a Daily Metta article as a favorite. This could then be synched with the wp server so that if we star on the local Android device it is shown online


### Weekly meetings
We would like to have weekly meetings for the volunteers where also one person connected with the Metta Center (maybe Stephanie) can join us for a short while also. This is good for many reason, one reason is that it creates a connection to the Metta Center and motivation for the volunteers
 
We could ask the person from Metta Center to install what we have so far and comment on this

#### Time
15:00 GMT is ok for both Sky, Prashant and Tord and would cover everyone from California to India


### Todo
* [ ] Tord: Looking into Atom feeds, trying to understand them in general and trying to understand how they work in a wordpress context
  * [ ] Tord: Investigating if there is support for Atom/RSS in Android (there is support for XML at least)
* [ ] Tord: Setting up a time each week (and fixes the mic :) ) when we can meet
  * [ ] Tord: Contacting Stephanie to see if someone from Metta Center can join us for a short while each week (maybe 5-10 minutes)
* [ ] Prashanth: Getting the development environment up and running

***

### Other thoughts Tord had after the meeting
* Do we want to use push or pull for the new articles?
