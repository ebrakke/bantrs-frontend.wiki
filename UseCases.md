# Use Cases for Bantrs
Here is a small list of use cases that we identified for Bantrs:

ID | Primary Actor | Use Case Title
:---:|:---------------:|:---------------:
1 | User | Discover Rooms
2 | User | Create a Room
3 | User | Room
4 | User | Active Room Feed

---
## Discover Topics
**ID**: 1  
**Created By**: Erik Brakke  
**Date Created**: 3/15/2015

Category | Description
:---|:---
Actors | User
Description | A page where users can discover rooms on a map
Trigger | User has logged in and clicked on the "Discover" button from the front page.<br> A user's latitude and longitude must be gathered as well
Preconditions | 1. User must be logged in <br> 2. User must allow access to location data
Postconditions | 1. User has clicked on a room <br> 2. User goes back to the front page
Normal Flow | 1.0 User views a map of nearby popular rooms to join
Alternative Flow | 1.1 User can view "New" posts by sorting by most recently created <br> 1.2 User can click on the "list" button to views the rooms as a list
Exceptions | 1.0.E.1 There are no rooms available. No dots will appear <br> 1.1.E.1 Same as 1.0.E.1 <br> 1.2.E.1 Same as 1.0.E.1
Includes | Location, Rooms
Priority | High.  Allows users to find pages in their area
Frequency of Use | Very frequent.  This is how users will find rooms
Business Rules | Not liable for any content that is posted to a room
Special Requirements | Need location enabled
Assumptions | User has internet and has allowed access to their location
Notes and Issues | Figuring out the layout of the map view

** Revision History **


Name | Date | Reason for Change | Version  
---|---|---|---
Erik Brakke | 3/15/2015 | Added proper numbering | 1.1

---

## Create Room
**ID**: 2  
**Created By**: Logan Bernard  
**Date Created**: 3/15/2015  

Category | Description
---|---
Actors | Users
Description | Creation of a topic to spark conversation
Trigger | A user clicks a create button and provides the topic’s info (e.g. viewing radius, title, content)
Preconditions | 1. User must be logged in <br> 2. User must allow location data access
Postconditions | 1. The topic is stored in the DB, if finalized<br>2. Users within the topic’s radius now can join the topic
Normal Flow | 2.0 A user creates a new topic which becomes joinable
Alternative Flows | 2.1 Users can create topics of varying content
Exceptions | 2.0.E.1 A user attempts to create a topic while not logged in. They are prompted to login before posting topic <br> 2.1.E.1 A user attempts to create a topic while not providing location data. They are prompted to allow location data before posting topic
Includes | Location, User
Priority | Very high – enables user interaction
Frequency of Use | Frequently
Business Rules | Not liable for any content that are posted
Special Requirements | Need location enabled, user logged in
Assumptions | User has an internet connection.  User is interested in sharing content and conversing with others nearby
Notes and Issues | Potential for duplicate topics.  Readily accessible across the web application while logged in.

** Revision History **

Name | Date | Reason for Change | Version  
---|---|---|---

## Room
**ID**: 3  
**Created By**: Erik Brakke  
**Date Created**: 2/25/2015  

Category | Description
---|---
Actors | Users
Description | A page to communicate about a specific topic with other users
Trigger | Creating content – A user posts content to the website and a topic room is created <br> Join a room – A user joins a topic room.
Preconditions | 1. User must be logged in <br> 2. There must be content
Postconditions | 1. If user left a comment, it is updated in the DB <br> 2. If the user left the room, update the membership DB <br> 3. If user decides to join room, membership DB is updated
Normal Flow | 3.0 Reading and writing comments to and from the DB
Alternative Flows | 3.1 User clicks on link to content <br> 3.2 Message style chat room as opposed to comments
Exceptions | 3.0.E.1 Room get deleted.  User gets bumped out to their main feed <br> 3.1.E.1 Content no longer exists. User will see the error page of whatever web browser they are using <br> 3.2.E.1 User is using message style and the owner of the room changes it to comment style. User's message will just be treated as a comment
Includes | Room settings, User page,
Priority | HIGH. Main use case
Frequency of Use | Constantly.  This is the meat of the website.
Business Rules | Not liable for any content that are posted
Special Requirements | Need location enabled.  
Assumptions | User has an internet connection.  Users care about the content that is posted to a room.
Notes and Issues | How rooms get deleted.  Message style vs. comment style

** Revision History **

Name | Date | Reason for Change | Version  
---|---|---|---
Erik | 3/15/2015 | Added proper numbering | 1.1

## Active Room Feed
**ID**: 4  
**Created By**: Erik Brakke  
**Date Created**: 5/02/2015  

Category | Description
---|---
Actors | Users
Description | The homepage where a user can see all of his active rooms
Trigger | Logging into the site
Preconditions | 1. User must be logged in
Postconditions | 1. User can click and enter a room <br> 2. User can click "archived" to view archived rooms <br> 3. User can swipe up on a room to archive it
Normal Flow | 4.0 View active rooms and enter them
Alternative Flows | 4.1 Archive an active room
Exceptions | 4.0.E.1 Room get deleted.  The room will no longer appear in the feed
Includes | Room settings, User page
Priority | High. Users will see this every time they log on
Frequency of Use | Constantly.  This is the main page for the user
Business Rules | Not liable for any content that are posted
Special Requirements | Need location enabled.  
Assumptions | User has an internet connection.  Users want to save rooms
Notes and Issues | Do we actually want to delete rooms?

** Revision History **

Name | Date | Reason for Change | Version  
---|---|---|---
