# Product Backlog
The following represents a backlog of the Event Lottery Application. This backlog details the user stories for the application with corresponding risk levels of their implementation, as well as the estimate for the story points (representing the relative time for implementation) required of each specific user story. The backlog for each individual role is detailed in a separate table for ease of understanding.

## Role: User

| User Story ID | Description                                                                                          | Story Points | Risk Level   |
| ------------- | ---------------------------------------------------------------------------------------------------- | ------------ | ------------ |
| US 01.01.01   | As an entrant, I want to join the waiting list for a specific event                                  |              | low             |
| US 01.01.02   | As an entrant, I want to unjoin a waiting list for a specific event                                  |              |   low             |
| US 01.02.01   | As an entrant, I want to provide my personal information such as name, email and optional phone number in the app |              |  medium            |
| US 01.02.02   | As an entrant I want to update information such as name, email and contact information on my profile |              | medium             |
| US 01.03.01   | As an entrant I want to upload a profile picture for a more personalized experience                   |              |    low          |
| US 01.03.02   | As an entrant I want remove profile picture if need be                                               |              | low             |
| US 01.03.03   | As an entrant I want my profile picture to be deterministically generated from my profile name if I haven't uploaded a profile image yet. |              | high             |
| US 01.04.01   | As an entrant I want to receive notification when chosen from the waiting list (when I "win" the lottery) |              | low              |
| US 01.04.02   | As an entrant I want to receive notification of not chosen on the app (when I "lose" the lottery)    |              |   low           |
| US 01.04.03   | As an entrant I want to opt out of receiving notifications from organizers and admin                 |              | low              |
| US 01.05.01   | As an entrant I want another chance to be chosen from the waiting list if a selected user declines an invitation to sign up |              | low             |
| US 01.05.02   | As an entrant I want to be able to accept the invitation to register/sign up when chosen to participate in an event |              |  low            |
| US 01.05.03   | As an entrant I want to be able to decline an invitation when chosen to participate in an event       |              |   low           |
| US 01.06.01   | As an entrant I want to view event details within the app by scanning the promotional QR code         |              |  low            |
| US 01.06.02   | As an entrant I want to be able to be sign up for an event by scanning the QR code                    |              |    medium          |
| US 01.07.01   | As an entrant, I want to be identified by my device, so that I don't have to use a username and password |              |   medium           |

## Role: Organizer

| User Story ID | Description                                                                                          | Story Points | Risk Level   |
| ------------- | ---------------------------------------------------------------------------------------------------- | ------------ | ------------ |
| US 02.01.01   | As an organizer I want to create a new event and generate a unique promotional QR code that links to the event description and event poster in the app |              | high             |
| US 02.01.04   | As an organizer I want to store hash data of the generated QR code in my database                     |              | high             |
| US 02.02.01   | As an organizer I want to view the list of entrants who joined my event waiting list                  |              |  low            |
| US 02.02.02   | As an organizer I want to see on a map where entrants joined my event waiting list from               |              |   low           |
| US 02.03.01   | As an organizer I want to OPTIONALLY limit the number of entrants who can join my waiting list        |              |    low          |
| US 02.04.01   | As an organizer I want to upload an event poster to provide visual information to entrants            |              |   low           |
| US 02.04.02   | As an organizer I want to update an event poster to provide visual information to entrants            |              |     medium         |
| US 02.05.01   | As an organizer I want to send a notification to chosen entrants to sign up for events                |              |   low           |
| US 02.05.02   | As an organizer I want to set the system to sample a specified number of attendees to register for the event |              |     low         |
| US 02.05.03   | As an organizer I want to be able to draw a replacement applicant from the pooling system when a previously selected applicant cancels or rejects the invitation |              |    medium          |
| US 02.06.03   | As an organizer I want to view a list of all chosen entrants who are invited to apply                 |              |        low      |
| US 02.06.03   | As an organizer I want to see a list of all the canceled entrants                                     |              |        low      |
| US 02.06.04   | As an organizer I want to see a final list of entrants who enrolled for the event                     |              |   low           |
| US 02.06.05   | As an organizer I want to cancel entrants that declined signing up for the event                      |              |     medium         |
| US 02.07.01   | As an organizer I want to send notifications to all entrants on the waiting list                      |              |      low        |
| US 02.07.02   | As an organizer I want to send notifications to all selected entrants                                 |              |       low       |
| US 02.07.03   | As an organizer I want to send a notification to all canceled entrants                                |              |     medium         |

## Role: Admin

| User Story ID | Description                                                                                          | Story Points | Risk Level   |
| ------------- | ---------------------------------------------------------------------------------------------------- | ------------ | ------------ |
| US 03.01.01   | As an administrator, I want to be able to remove events                                               |              |         high     |
| US 03.02.01   | As an administrator, I want to be able to remove profiles                                             |              |       high       |
| US 03.03.01   | As an administrator, I want to be able to remove images                                               |              |     high         |
| US 03.03.02   | As an administrator, I want to be able to remove hashed QR code data                                  |              |        high      |
| US 03.04.01   | As an administrator, I want to be able to browse events                                               |              |         low     |
| US 03.05.01   | As an administrator, I want to be able to browse profiles                                             |              |          low    |
| US 03.06.01   | As an administrator, I want to be able to browse images                                               |              |         low     |
| US 03.07.01   | As an administrator I want to remove facilities that violate app policy                               |              |        high      |
