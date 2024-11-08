# Product Backlog
The following represents a backlog of the Event Lottery Application. This backlog details the user stories for the application with corresponding risk levels of their implementation, as well as the estimate for the story points (representing the relative time for implementation) required of each specific user story. The backlog for each individual role is detailed in a separate table for ease of understanding. The story points are represent on a scale which follows a scale of (1,2,3,4,5) to represent the relative expected time for implementation for each feature relating to the given user stories (given 1 is easiest and 5 is hardest). The risk level is denoted with a label (low, medium, or high) depending on the relative risk that the given feature poses to affecting the general app functionality. 

## Role: User

| User Story ID | Description                                                                                          | Story Points | Risk Level   |
| ------------- | ---------------------------------------------------------------------------------------------------- | ------------ | ------------ |
| US 01.01.01   | As an entrant, I want to join the waiting list for a specific event          |1              | high            |
| US 01.01.02   | As an entrant, I want to unjoin a waiting list for a specific event|  1             |   high             |
| US 01.02.01   | As an entrant, I want to provide my personal information such as name, email and optional phone number in the apps|  2            |  High            |
| US 01.02.02   | As an entrant I want to update information such as name, email and contact information on my profile|     1         | medium             |
| US 01.03.01   | As an entrant I want to upload a profile picture for a more personalized experience |    1          |    low          |
| US 01.03.02   | As an entrant I want remove profile picture if I no longer want my current one |   1           | low             |
| US 01.03.03   | As an entrant I want my profile picture to be deterministically generated from my profile name if I haven't uploaded a profile image yet |    2          | low             |
| US 01.04.01   | As an entrant I want to receive notification when chosen from the waiting list (when I "win" the lottery)|      2        | low              |
| US 01.04.02   | As an entrant I want to receive notification of not chosen on the app (when I "lose" the lottery)|      2        |   low           |
| US 01.04.03   | As an entrant I want to opt out of receiving notifications from organizers and admins so I don't receive more notifications than I want to              |       1       | low              |
| US 01.05.01   | As an entrant I want another chance to be chosen from the waiting list if a selected user declines an invitation to sign up 1              | medium             | 
| US 01.05.02   | As an entrant I want to be able to accept the invitation to register/sign up when chosen to participate in an event|    1          |              high |
| US 01.05.03   | As an entrant I want to be able to decline an invitation when chosen to participate in an event|      1        |   medium           |
| US 01.06.01   | As an entrant I want to view event details within the app by scanning the promotional QR code|      3        |  low            |
| US 01.06.02   | As an entrant I want to be able to be sign up for an event by scanning the QR code |     3         |    low          |
| US 01.07.01   | As an entrant, I want to be identified by my device, so that I don't have to use a username and password|       2       |   low          |

## Role: Organizer

| User Story ID | Description                                                                                          | Story Points | Risk Level   |
| ------------- | ---------------------------------------------------------------------------------------------------- | ------------ | ------------ |
| US 02.01.01   | As an organizer I want to create a new event and generate a unique promotional QR code that links to the event description and event poster in the app |      3        | low             |
| US 02.01.04   | As an organizer I want to store hash data of the generated QR code in my database                     |       4       | medium             |
| US 02.02.01   | As an organizer I want to view the list of entrants who joined my event waiting list                  |       1       |  low            |
| US 02.02.02   | As an organizer I want to see on a map where entrants joined my event waiting list from               |       2       |   low           |
| US 02.03.01   | As an organizer I want to OPTIONALLY limit the number of entrants who can join my waiting list        |        2      |    medium         |
| US 02.04.01   | As an organizer I want to upload an event poster to provide visual information to entrants            |       1       |   low           |
| US 02.04.02   | As an organizer I want to update an event poster to provide visual information to entrants            |         1     |     low         |
| US 02.05.01   | As an organizer I want to send a notification to chosen entrants to sign up for events                |         1     |   low           |
| US 02.05.02   | As an organizer I want to set the system to sample a specified number of attendees to register for the event |      1        |     low         |
| US 02.05.03   | As an organizer I want to be able to draw a replacement applicant from the pooling system when a previously selected applicant cancels or rejects the invitation |      2        |    medium          |
| US 02.06.01   | As an organizer I want to view a list of all chosen entrants who are invited to apply                 |     1         |        low      |
| US 02.06.02   | As an organizer I want to see a list of all the canceled entrants                                     |       2       |        medium      |
| US 02.06.03   | As an organizer I want to see a final list of entrants who enrolled for the event                     |      1        |   low           |
| US 02.06.04   | As an organizer I want to cancel entrants that declined signing up for the event                      |     2         |     medium         |
| US 02.07.01   | As an organizer I want to send notifications to all entrants on the waiting list                      |      1        |      low        |
| US 02.07.02   | As an organizer I want to send notifications to all selected entrants                                 |      1        |       low       |
| US 02.07.03   | As an organizer I want to send a notification to all canceled entrants                                |       1       |     medium         |

## Role: Admin

| User Story ID | Description                                                                                          | Story Points | Risk Level   |
| ------------- | ---------------------------------------------------------------------------------------------------- | ------------ | ------------ |
| US 03.01.01   | As an administrator, I want to be able to remove events                                               |      5        |         high     |
| US 03.02.01   | As an administrator, I want to be able to remove profiles                                             |       3       |       high       |
| US 03.03.01   | As an administrator, I want to be able to remove images                                               |       2       |     high         |
| US 03.03.02   | As an administrator, I want to be able to remove hashed QR code data                                  |       5       |        high      |
| US 03.04.01   | As an administrator, I want to be able to browse events                                               |        1      |         low     |
| US 03.05.01   | As an administrator, I want to be able to browse profiles                                             |       1      |          low    |
| US 03.06.01   | As an administrator, I want to be able to browse images                                               |       1       |         low     |
| US 03.07.01   | As an administrator I want to remove facilities that violate app policy                               |        3      |        high      |

## Implementation
### User
| User Story ID | Description                                                               | Implementation |
| ------------- | --------------------------------------------------------------------------| -------------------------------------------------------|
| US 01.01.01   | As an entrant, I want to join the waiting list for a specific event  | Users can scan a QR code that will take them to a page that will allow them to join a waitlist for the lottery system
| US 01.01.02   | As an entrant, I want to unjoin a waiting list for a specific event| Users can click on an event and can press the leave button          
| US 01.02.01   | As an entrant, I want to provide my personal information such as name, email and optional phone number in the app| Upon a brand new device ID, users will be given a page to enter all their information
| US 01.02.02   | As an entrant I want to update information such as name, email and contact information on my profile | Users will have a profile page that they can readily update by presses the edit buttons
| US 01.03.01   | As an entrant I want to upload a profile picture for a more personalized experience | Users can press edit profile picture, and their android gallery will be pulled up
| US 01.03.02   |As an entrant I want remove profile picture if need be | Users can press a delete button to remove the current profile picture
| US 01.03.03   | As an entrant I want my profile picture to be deterministically generated from my profile name if I haven't uploaded a profile image yet| When there is no profile picture or current profile picture is deleted, a profile picture will be generated using the first letter of their first name
| US 01.04.01   | As an entrant I want to receive notification when chosen from the waiting list (when I "win" the lottery) | A notification system that runs on a loop and will send a notification out when there is an appropriate change detected in the current database
| US 01.04.02   | As an entrant I want to receive notification of not chosen on the app (when I "lose" the lottery) | Same as above
| US 01.04.03   | As an entrant I want to opt out of receiving notifications from organizers and admin  | User profiles will have a notifications setting that lets them choose what notifications they want to receive 
| US 01.05.01   | As an entrant I want another chance to be chosen from the waiting list if a selected user declines an invitation to sign up | If any user declines their invitation the system will run the lottery system to choose another user
| US 01.05.02   | As an entrant I want to be able to accept the invitation to register/sign up when chosen to participate in an event| A user will be given a notification with an option to accept or decline, they will also have an alerts tab that keeps each invite that they can accept/decline
| US 01.05.03   | As an entrant I want to be able to decline an invitation when chosen to participate in an event| Same as above
| US 01.06.01   | As an entrant I want to view event details within the app by scanning the promotional QR code| A QR code will be linked to an events page that display the details of the event         
| US 01.06.02   | As an entrant I want to be able to be sign up for an event by scanning the QR code| When Users scan a QR code, a event page with a join waitlist button will appear alongside event details                    
| US 01.07.01   | As an entrant, I want to be identified by my device, so that I don't have to use a username and password| A device ID will be taken the first time a user opens the app that will be kept in a database where upon their next login will allow them to enter without username or password

### Organizer
-----------------------------------------------------------------------------------------------------------------------------
| User Story ID | Description                                                                                          | Implementation |
| ------------- | ---------------------------------------------------------------------------------------------------- | ------------ |
| US 02.01.01   | As an organizer I want to create a new event and generate a unique promotional QR code that links to the event description and event poster in the app| An organizer will have a drawer with all the functions such as creating an event and that will generate a QR code
| US 02.01.04   | As an organizer I want to store hash data of the generated QR code in my database | An event entry will be submitted when event is created that will store all information for an event
| US 02.02.01   | As an organizer I want to view the list of entrants who joined my event waiting list | Above
| US 02.02.02   | As an organizer I want to see on a map where entrants joined my event waiting list from | Above
| US 02.03.01   | As an organizer I want to OPTIONALLY limit the number of entrants who can join my waiting list | Above
| US 02.04.01   | As an organizer I want to upload an event poster to provide visual information to entrants  | Above
| US 02.04.02   | As an organizer I want to update an event poster to provide visual information to entrants   | Above
| US 02.05.01   | As an organizer I want to send a notification to chosen entrants to sign up for events | When organizer clicks on event they created, they will be given a menu with all the required buttons
| US 02.05.02   | As an organizer I want to set the system to sample a specified number of attendees to register for the event | Above
| US 02.05.03   | As an organizer I want to be able to draw a replacement applicant from the pooling system when a previously selected applicant cancels or rejects the invitation | Above
| US 02.06.01   | As an organizer I want to view a list of all chosen entrants who are invited to apply | Above
| US 02.06.02   | As an organizer I want to see a list of all the canceled entrants    | Above
| US 02.06.03   | As an organizer I want to see a final list of entrants who enrolled for the event | Above
| US 02.06.04   | As an organizer I want to cancel entrants that declined signing up for the event  | Above
| US 02.07.01   | As an organizer I want to send notifications to all entrants on the waiting list | Above
| US 02.07.02   | As an organizer I want to send notifications to all selected entrants   | Above
| US 02.07.03   | As an organizer I want to send a notification to all canceled entrants  | Above

### Admin
----------------------------------------------------------------------------------------------------
| User Story ID | Description                                                                                          |  Implementation |
| ------------- | ---------------------------------------------------------------------------------------------------- | ------------ |
| US 03.01.01   | As an administrator, I want to be able to remove events                                               | When an admin logs in, they will have a drawer that contains all the functions they may need such as the remove events, to browse images, to remove facilities
| US 03.02.01   | As an administrator, I want to be able to remove profiles                                             | Above
| US 03.03.01   | As an administrator, I want to be able to remove images                                               | Above 
| US 03.03.02   | As an administrator, I want to be able to remove hashed QR code data                                  |  Above
| US 03.04.01   | As an administrator, I want to be able to browse events                                               |  Above
| US 03.05.01   | As an administrator, I want to be able to browse profiles                                             |  Above
| US 03.06.01   | As an administrator, I want to be able to browse images                                               |   Above
| US 03.07.01   | As an administrator I want to remove facilities that violate app policy                               |   Above
