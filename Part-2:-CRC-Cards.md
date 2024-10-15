| User | |
| ---- | ------------- |
| Responsibilities | Collaborators |
| Stores account information (name, email, phone number ) | Entrant |
| Stores user roles (entrant, organizer, administrator) | Organizer |
| Stores user profile image | Administrator |
| Stores notification status | SendNotifications |

| Entrant | |
| ---- | ------------- |
| Responsibilities | Collaborators |
|Signs up for events | Event |
Join/unjoin event waiting list | EditProfileFragment | 
Edits/views profile | Invitation | 
Provides email/phone number | ViewEventFragment | 
Receives/disable notifications | RegisterFragment |
Accepts/decline invitations | Profile |
Views events  |ViewProfileFragment |
Search events 
Scans QR code | 

| Organizer || 
| ---- | ------------- |
| Responsibilities | Collaborators | 
| -create a new event | Event |
-generate QR code for new event | EditProfileFragment | 
-store QR code | Facility |
-view list of entrants on waiting list | AddEventFragment | 
-view map of where entrants joined | Views | 
-have option to limit waiting list | EditEventFragment |
-add poster for event | SendNotifications | 
-edit/delete current poster for event | GenerateChosen | 
-send notification to chosen entrants for events | ReplaceCancelled | 
-get system to sample a certain number of attendees | Entrant |
-draw replacements if chosen entrants decline | CancelEntrant | 
-view a list of all chosen entrants | ViewEventFragment |
-view a list of all cancelled entrants | Profile | 
-view list of entrants enrolled for the event | ViewProfileFragment | 
-cancel entrants that declined to enroll
-send notification to those on waiting list
-send notification to those selected
-send notification to those who cancelled|

| Administrator || 
| ---- | ------------- |
| Responsibilities | Collaborators | 
|-removes events | Event | 
-removes profiles | Organizer |
-removes QR codes | Entrant | 
-browses events | RemoveClass | 
-browses profiles | SearchAndView |
-browses images | EditProfileFragment | 
-removes facilities that violate app policy | ViewEventFragment| 
| | ViewProfileFragment | 
| | Profile |

| Event || 
| ---- | ------------- | 
| Responsibilities | Collaborators | 
| -tracks event date | Entrant |
-stores facility | Organizer |
-tracks those registered for event | GenerateChosen | 
-stores event description | Facility |
-stores event waiting list | AddEventFragment | 
-stores entrants who  have been chosen | EditEventFragment |
-stores event image | ViewEventFragment


| GenerateChosen || 
| ---- | ------------- | 
| Responsibilities | Collaborators | 
| -chooses a select amount of entratnts at random and generate a list | Entrant | 
| | Organizer | 
| | Event |

| Facility || 
| ---- | ------------- | 
| Responsibilities | Collaborators | 
| -containts the location at which the event will be held | Organizer
-run by the organizer of the event that is being held there | Administrator |
| | Event | 


| Profile || 
| ---- | ------------- | 
| Responsibilities | Collaborators | 
| -contains the information about users, like their username, their user ID, their notification status, email address,  phone number | Organizer |
| | Entrant | 
| | Administrator | 
| | EditProfileFragment | 
| | ViewProfileFragment


| AddEventFragment || 
| ---- | ------------- | 
| Responsibilities | Collaborators | 
| -allows organizer to add event and gets the facility, event description and event name (and a poster if desired) | Event |
| | Organizers | 
| | Facility | 

| EditEventFragment || 
| ---- | ------------- | 
| Responsibilities | Collaborators | 
| -allows organizer to edit event they currently have, including editing poster, event name, description and facility | Event |
| | Organizer | 
| | Facility | 

| EditProfileFragment || 
| ---- | ------------- | 
| Responsibilities | Collaborators | 
| -allows users to edit their profile, meaning they can add a profile picture, edit their phone number and email, and change their notification status | Event | 
| | Organizer | 
| | Administrator | 

| Views|| 
| ---- | ------------- | 
| Responsibilities | Collaborators | 
| -allows organizer to view map of where the entrants who have joined the waiting list | Entrant |
-allows organizer to view entrants who have registered to join the waiting list for a particular event | Organizer | 
-allows organizer to view entrants who they have cancelled/have cancelled themselves from the event | Event | 
-allows organizer to view entrants who have been chosen for  the event 
-allows organizer to view entrants who have been selected and accepted the invitation to the event 
-allows organizer to choose what they want to view | 

| ViewEventFragment|| 
| ---- | ------------- | 
| Responsibilities | Collaborators | 
|-contains the view of the event, like the event date, details, image and finally, allows them to sign up for events  | Entrant |
| | Organizer | 
| | Administrator | 
| | RegisterFragment | 
| | Event | 

| ViewProfileFragment|| 
| ---- | ------------- | 
| Responsibilities | Collaborators | 
|-contains the view of the profile, like notification status, number, email etc | Profile | 
| | EditProfileFragment | 

| RegisterFragment|| 
| ---- | ------------- | 
| Responsibilities | Collaborators | 
|-enables entrants to register for the events they want to| Entrant | 
| | ViewEventFragment | 
| | Event | 

| Invitation|| 
| ---- | ------------- | 
| Responsibilities | Collaborators | 
|-notifies selected entrants that they have been selected and gives them the opportunity to accept the invitation, decline the invitation, or cancel the invitation (which adds them to the proper list--> waiting list, selected list, cancelled list)| Entrant | 
| | Organizer | 
| | GenerateChosen | 
| | Event | 

| SendNotifications|| 
| ---- | ------------- |
| Responsibilities | Collaborators | 
|-allows organizers to send notifications of their choice to a group of entrants who are either on their event's waiting list, on their event's chosen list, or on their event's cancelled list | Entrant |
| | Organizer | 
| | Event | 

| ReplaceCancelled|| 
| ---- | ------------- |
| Responsibilities | Collaborators | 
|-replaces the entrants who were chosen for an event, but choose not to attend/decline their invitation | Entrant | 
| | Organizer | 
| | GenerateChosen | 
| | Event | 

| CancelEntrant|| 
| ---- | ------------- |
| Responsibilities | Collaborators | 
|-allows organizer to  cancel specific selected entrants| Entrant | 
| | Organizer | 
| | Event| 

| SearchAndView|| 
| ---- | ------------- |
| Responsibilities | Collaborators | 
|-allows administrator to search and/or browse specific events | Event |
-allows administrator to search and/or browse specific profile | ViewEventFragment |
-allows administrator to search and/or browse images used in the app | Profile| 
| | ViewProfileFragment | 

| RemoveClass|| 
| ---- | ------------- |
| Responsibilities | Collaborators | 
|-allows administrator to remove specific events from the app  | Entrant |
-allows administrator to remove specific profiles of entrants and/or organizers from the app | Event |
-allows administrator to remove specific images from the app | Profile| 
-allows administrator to remove QR code from app and database | Organizer | 