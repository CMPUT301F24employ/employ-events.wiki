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
Views events 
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
-view list of entrants enrolled for the event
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
| | Profile |

