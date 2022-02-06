## Site Architecture

### Pages

#### Home page

Purpose: current home page that will be the landing page at site launch

Path: ```src/pages/Home```

Structure:
- ```index.js``` is the parent file that contains its own style section and ```Home```, ```MarketingSection```, and ```CallToAction``` components
- ```sections``` subdirectory contains ```NotableUsersSection.js``` and ```TrendingTopicsSection.js``` components
- There is a ```notableUsers``` list that is defined in ```NotableUsersSection.js``` that contains info for CTI contributor orgs
- ```index.js``` imports ```NotableUsersSection``` and ```TrendingTopicsSection```.  It also imports ```GetStartedCard``` from ```src/components```
- ```Home``` component contains all of the home page and displays the following components from top to bottom: ```MarketingSection```, ```CallToActionSection```, ```NotableUsersSection```, ```TrendingTopicsSection```, ```GetStartedCard```
