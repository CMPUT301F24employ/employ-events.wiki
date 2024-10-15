

| Entrant | |
| ---- | ------------- |
| Responsibilities | Collaborators |
| Signs up for events | Event |
| Join/unjoin event waiting list | EditProfileFragment | 
| Edits/views profile | Invitation | 
| Provides email/phone number | ViewEventFragment | 
| Receives/disable notifications | RegisterFragment |
| Accepts/decline invitations | Profile |
| Views event status | ViewProfileFragment |
| Scans QR code | |

| Organizer || 
| ---- | ------------- |
| Responsibilities | Collaborators | 
| Create event | Event |
| Generate QR code | EditProfileFragment | 
| Store QR code | Facility |
| Display lists of entrants | AddEventFragment | 
| Display map of entrant join locations | Views | 
| Optionally set waiting list capacity | EditEventFragment |
| Upload event poster | SendNotifications | 
| Remove event poster | GenerateChosen | 
| Send notifications | ReplaceCancelled | 
| Sample a specified number of attendees | Entrant |
| Draw replacements | CancelEntrant | 
| Cancel entrants |


| Administrator || 
| ---- | ------------- |
| Responsibilities | Collaborators | 
| Removes events | Event | 
| Removes profiles | Organizer |
| Removes QR codes | Entrant | 
| Browse events | RemoveClass | 
| Browses profile | SearchAndView |
| Browses images | EditProfileFragment | 
| Removes facilities | ViewEventFragment| 
| | ViewProfileFragment | 
| | Profile |

| Event || 
| ---- | ------------- | 
| Responsibilities | Collaborators | 
| Stores event date | Entrant |
| Stores facility | Organizer |
| Stores event registered users | GenerateChosen | 
| Stores event description | Facility |
| Stores event waiting list | AddEventFragment | 
| Stores event chosen entrants | EditEventFragment |
| Stores event poster | ViewEventFragment |

| GenerateChosen || 
| ---- | ------------- | 
| Responsibilities | Collaborators | 
| Randomly sample specified amount of entrants from the waiting list | Entrant, Organizer, Event |
| Draw replacement entrants|

| Facility || 
| ---- | ------------- | 
| Responsibilities | Collaborators | 
| Stores the location at which the event will be held | Organizer
| Stores the name of the facility | Organizer |


| Profile || 
| ---- | ------------- | 
| Responsibilities | Collaborators | 
| Stores account information (name, email, phone number ) | Entrant |
| Stores user roles (entrant, organizer, administrator) | Entrant, Organizer, Admin |
| Stores user profile image |  |
| Stores notification status | SendNotifications |
| Displays and Edits Profile Information | EditProfileFragment, ViewProfileFragment |


| AddEventFragment || 
| ---- | ------------- | 
| Responsibilities | Collaborators | 
| Add event - displaying input fields | Event |
| | Organizers | 
| | Facility | 

| EditEventFragment || 
| ---- | ------------- | 
| Responsibilities | Collaborators | 
| Edit event - display alterable event information fields | Event |
| | Organizer | 
| | Facility | 

| EditProfileFragment || 
| ---- | ------------- | 
| Responsibilities | Collaborators | 
| Edit user profile - display alterable user information fields | Event | 
| | Organizer | 
| | Administrator | 

| Views|| 
| ---- | ------------- | 
| Responsibilities | Collaborators | 
| View map of entrant join locations | Entrant |
| View entrant waiting list | Organizer | 
| View cancelled/declined entrants | Event | 
| View chosen entrants |
| View registered entrants |
| Select entrant view | 

| ViewEventFragment|| 
| ---- | ------------- | 
| Responsibilities | Collaborators | 
| Contains the view of the event, like the event date, details, image and finally, allows them to sign up for events  | Entrant, Organizer, Administrator, RegisterFragment, Event | 

| ViewProfileFragment|| 
| ---- | ------------- | 
| Responsibilities | Collaborators | 
| Contains the view of the profile, like notification status, number, email etc | Profile, EditProfileFragment | 

| RegisterFragment|| 
| ---- | ------------- | 
| Responsibilities | Collaborators | 
| Register for event | Entrant, ViewEventFragment, Event | 

| Invitation|| 
| ---- | ------------- | 
| Responsibilities | Collaborators | 
| Accept/decline invitation to register for event | Entrant, Organizer, GenerateChosen, Event, SendNotifications | 

| SendNotifications|| 
| ---- | ------------- |
| Responsibilities | Collaborators | 
| Send notifications to specified audience | Entrant, Organizer, Admin, Event, Facility |


| CancelEntrant|| 
| ---- | ------------- |
| Responsibilities | Collaborators | 
| Cancel specific selected entrants| Entrant, Organizer, Event | 

| SearchAndView|| 
| ---- | ------------- |
| Responsibilities | Collaborators | 
| Browse events | Event, Admin |
| Browse or search for user profiles | ViewEventFragment, Admin |
| Browse images | Profile, ViewProfileFragment, Admin | 

| RemoveClass|| 
| ---- | ------------- |
| Responsibilities | Collaborators | 
| Remove events | Event, Admin |
| Remove user profiles | Profile, Admin |
| Remove images | Entrant, Admin | 
| Remove QR code hash data | Organizer, Admin | 