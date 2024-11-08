## Meetings
| MM/DD/YY | Members | Time Spent | Meeting Notes |
| -------- | ------- | ---------- | ---- |
| 10/03/24 | Everyone | 3 Hours | Planned everything out and laid the groundwork |
| 10/07/24 | Connor, Jasleen, Sahara, Aasvi | 1.5 Hours | Worked on screens in the storyboard |
| 10/16/24 | Everyone | 0.5 Hours | Discussed which user stories to complete for half-way checkpoint |
| 10/22/24 | Everyone | 0.5 Hours | |
| 11/05/24 | Connor, Jasleen, Sahara, Aasvi, and Tina | ~ 4 Hours | Worked on app and fixed issues |


## Individual Tasks
### Aaronplayz14 / Aaron C.

| MM/DD/YY | Tasks / Progress Comments | |
| -------- | ---- | ---------- |
| 10/07/24 | Worked on screens in the storyboard | |
| 10/08/24 | Worked on screens in the storyboard | |
| 10/08/24 | Worked on screens in the storyboard | |

### Aasvi-Kochhar / Aasvi K.

| MM/DD/YY | Tasks / Progress Comments | | 
| -------- | ---- | ---------- |
| 10/11/24 | Worked on screen in storyboard | |
| 10/15/24 | Finalized storyboard and added closeups | |
| 10/21/24 | Worked on the classes for the organizer being able to see entrants in the waiting list, created the XML for the entrants in the waiting list, and added an events collection and waiting list subcollection in Firebase | |

### ConRobi / Connor R.

| MM/DD/YY | Task / Progress Comments | |
| -------- | ---- | ---------- |
| 10/14/24 | Created Storyboard Wiki page + grouped storyboard up by entrant, organizer, and admin + included what screens they can access ||
| 10/21/24 | Working on implementing QR code scanner and generating qr codes ||
| 10/22/24 | Helped work on viewing events for a facility and creating the fragment + xml for event list||
| 11/4/24 | Worked on creating a notification class and list of notifications for entrant side | Need to figure out how entrants receive notifications first |
| 11/7/24 | Reviewing UI and Unit tests and working on tests involving qr code data | Was stuck on using Mockito to make a mock firestore database |

### jasleeng16 / Jasleen G.

| MM/DD/YY | Task / Progress Comments | |
| -------- | ---- | ---------- |
| 10/07/24 | Worked on storyboard screens on Figma| |
| 10/09/24 | Worked on storyboard screens on Figma| |
| 10/14/24 | Worked on and edited storyboard screens on Figma. Then, uploaded them onto git.| |
| 11/04/24 | Worked on join button and event details page| |
| 11/05/24 | Finished implementing and testing join waitlist button and event details page| Leave button still remains and updating the registered list on the app |
| 11/06/24 | Started UI testing for profile| |
| 11/07/24 | Continued UI testing for profile| Issues with testing the pfp and firestore |
| 11/08/24 | Finished UI testing for profile and added minor stuff to others| Issues with testing the pfp persist |

### saharaKaulPersonal / Sahara K.

| MM/DD/YY | Task / Progress Comments ||
| -------- | ---- | ---------- |
| 10/04/24 | Started creating CRC cards | |
| 10/06/24 | Worked on creating CRC cards | |
| 10/10/24 | Finished creating sketches of CRC cards | |
| 10/14/24 | Transferred sketches of CRC cards to github and condensed the number of classes| |
| 10/20/24 | Created Event class and began to look into how to link it to firebase| |
| 10/21/24 | Created AddEventFragment and implemented it. Have yet to figure out how to link events to data base. Worked on implementing a date and time getter. Started working on implementing organizer ID in event, and figuring out how to add event to database using that ID, as well as figuring out how to get ID from user in AddEvent. Once finished, going to begin working on implementing edit event.| |
| 10/22/24 | Added date and time pickers to AddEventFragment and xml. Looking into uploading images, and started updating event constructors.|| 

### tina-machi / Tina L.

| MM/DD/YY | Task / Progress Comments | |
| -------- | ---- | ---------- |
| 10/01/24 | Create US's into Issues, Create Backlog (Team Planning), Create Wiki Home + Product Backlog Page| 
| 10/04/24 | Work on a few Storyboard screens | |
| 10/08/24 | Create Team Time Log Page / Template | |
| 10/09/24 | Update Each Issue with an "Acceptance Criteria" and estimated story-points and risk level. Updated Backlog Page to reflect changes and information about how the Backlog was created. | |
| 10/11/24 | Updated Figma Screens to represent US more accurately + after clarified questions + created new screens + reorganized layout  | 
| 10/12/24 | Updated Figma Screens to add in: missing Event Details Inputs/Text Views, Notifications Screen, Edit Entrant Unjoin Waiting List, Admin Actions, Scan QR, and designs of screens. Adjust Issues to updated US.| |
| 10/15/24 | Edit of CRC cards page | |
| 10/16/24 | Created app and pushed to git, created profile and facility screen xmls / refactoring previous values for navigation to show facility and profile page. Created firebase and added to app and gradles. | |
| 10/17/24 | Created edit profile UI screen / xml | |
| 10/18/24 | Created Profile Class, added firebase collection "userProfiles" that creates a document with device-id as the id. A profile is auto created if it is a new device-id. Adjusted xmls and having trouble aligning the firebase info with the textviews atm. | |
| 10/20/24 | Invited team to Firestone project as owners. Updated MainActivity and Profiles to use userProfiles documentIDs = users deviceID for more clarity. When launching app, it will check if a profile already exists with that device id, otherwise automatically create one (contact info default null). Implemented My Profile to show user's contact info, having trouble with it updating simultaneously when updating their field into on Firestone (need like a snapshot listener?). When refreshing app, it displays it correctly. Created EditProfile fragment/view yet to implement. | |
| 10/22/24 | Added navigation to edit profile fragment when pressing edit profile button on profile fragment. Implemented edit profile (missing image pfp still), but other contact info updates working. view profile displays changes. Added upload image frontend xml, fragment yet to be implemented but navigation is working. | |
| 10/23/24 | Implemented a requirement for name and email to be set by user upon first time opening app + when editing profile, adjusted the dialog cosmetics, having trouble with uploading images. | |