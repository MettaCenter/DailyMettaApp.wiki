https://groups.google.com/forum/#!topic/metta-center-developers/kDEF42IrZfk


### Presentation of where we are in the project
Taking about 10 minutes to show Michael the current state of the project and maybe going into the design a little while Michael is with us

[Wiki main page with project status](https://github.com/MettaCenter/DailyMettaApp/wiki)

### UX design

What we have so far: [{click to view/download}](https://drive.google.com/file/d/0B_YFLvEhbTAqcTFzUHV4ODdnQ1k/view?usp=sharing)

#### Overview: Three screens:
* 1. article (parent activity and starting activity)
* 2. pick date
* 3. search result (the search itself is done on the article screen, but in the android action bar) - displays a list of search results with titles to the left and dates to the right
* [ ] What do you think about this setup?

#### Design Challenge
We would like to use colors and margins to make clear that the search is not in the current text, but for all Daily Metta articles


### Organization

#### Volunteers

##### Commitment
* [ ] What is the commitment of the people already in the project?

#### Advertising
* [ ] What can we ask the volunteers to commit time-wise?
* [ ] What are we looking for?
  * Design
    * Text apps
  * Programming
    * Parsers, SAX, DOM, XmlPullParser
  * Test
    * Auto-test
  * More? documentation?


### Tech architecture

#### Choosing feed type
[ ] Are we going with RSS or Atom?

XML files:
* [daily_metta_rss](https://drive.google.com/file/d/0B_YFLvEhbTAqbUFERGc5V0hvb28/view?usp=sharing)
* [daily_metta_atom](https://drive.google.com/file/d/0B_YFLvEhbTAqbHU0TGpwd1RlRW8/view?usp=sharing)

#### Downloading data
Sky wrote:
> WordPress provides feeds for categories already. If we want to limit the date range, I suspect I’d have to make some modifications, but ideally I would suggest that if the app can use the standard feed(s) we will be in good shape already.
> 
> http://mettacenter.org/category/daily-metta/feed/
> 
> GET /category/daily-metta/feed/ HTTP/1.1
> Host: mettacenter.org
> Connection: close
> 
> http://mettacenter.org/category/daily-metta/feed/atom/
> 
> GET /category/daily-metta/feed/atom/ HTTP/1.1
> Host: mettacenter.org
> Connection: close

#### Parsing data [{link to issue}](https://github.com/MettaCenter/DailyMettaApp/issues/2)
Three alternatives:
* XmlPullParser
* SAX
* DOM parser
