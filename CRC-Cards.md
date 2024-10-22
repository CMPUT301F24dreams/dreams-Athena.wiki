

# ProfileActivity
| **Responsibilities**               | **Collaborators**            |
|-------------------------------------|-------------------------------|
| allows users of different categories and privileges to view, edit or delete their profile information| Entrant, Admin, Organizer|

# UserProfile
| **Responsibilities**               | **Collaborators**            |
|-------------------------------------|-------------------------------|
| Store the current user's personal information such as name, email, phone and profile picture | Entrant, Admin, Organizer |

# User
| **Responsibilities**      | **Collaborators**            |
|---------------------------|------------------------------|
|Parent class which represent a general user of the application| Entrant, Admin, Organizer|

# Activities for Different Types of Users:
--------------------------------------------------------------------

## EntrantActivity
| **Responsibilities**               | **Collaborators**            |
|-------------------------------------|-------------------------------|
| Join/Leave waiting lists, Accept or decline invitations for events, View event details via QR code| Event, Profile, NotificationCentre    |
|Provide/Update  personal information (name, email, phone, profile picture)|Profile
|Receive notifications for lottery results| NotificationCentre, Organizer
|Accept or decline invitations for events| NotificationCentre, Event
|View event details via QR code| Event
|extends the User class| User|


## OrganizerActivity
| **Responsibilities**               | **Collaborators**            |
|-------------------------------------|-------------------------------|
|Draw entrants from the waiting list and replace cancelled entrants  | Event, WaitingList, NotificationCentre, LotterySystem    |
|Create/Manage new events and facility profile | Event, EventController, Facility, FacilityController
|Upload event posters| EventController 
|View waiting lists and manage entrants| WaitListController
|Send notifications to entrants| NotificationCentre
|extends the User class| User|


## AdminActivity
| **Responsibilities**               | **Collaborators**            |
|-------------------------------------|-------------------------------|
| Remove events, profiles, images, QR code data and facilities, Browse events, profiles, and images| Event, Profile    |
| Browse events, profiles, and images| Event, Profile
| extends the User class| User|

# User Controllers

## MainController
| **Responsibilities**               | **Collaborators**            |
|-------------------------------------|-------------------------------|
| Communicate with all other controllers | Other Controllers |
| Send requests out to other controllers | |

## EntrantController
| **Responsibilities**               | **Collaborators**            |
|-------------------------------------|-------------------------------|
| Store a list of all entrants in EntrantList | ProfileDB |
| Get all entrant profile data from ProfileDB | NotificationCentre |
| Tell ProfileDB to delete an entrant | WaitlistController |
| Send updated entrant data from EntrantList to ProfileDB | |
| Update ProfileDB with new data from EntrantList | |
| Tell Entrant and EntrantList about updates/changes | |
| Accept notification data from NotificationCentre, send to entrant | |
| Send entrant data to waitlist upon registration | |
| Handle database interactions for entrant documents. | EntrantDBConnector |

## OrganizerController
| **Responsibilities**               | **Collaborators**            |
|-------------------------------------|-------------------------------|
| Store a list of all organizers in OrganizerList | ProfileDB |
| Get all organizer profile data from ProfileDB | EventController |
| Tell ProfileDB to delete an organizer | |
| Send updated organizer data from OrganizerList to ProfileDB | |
| Update ProfileDB with new data from OrganizerList | |
| Tell Organizer and OrganizerList about updates/changes | |
| Send organizer data\image uploads to event controller | |
| Handle database interactions for organizer documents.| OrganizerDBConnector|

## AdminController
| **Responsibilities**               | **Collaborators**            |
|-------------------------------------|-------------------------------|
| Store a list of all admins in AdminList | ProfileDB |
| Get all admin profile data from ProfileDB | |
| Tell ProfileDB to delete an admin | |
| Send updated admin data from AdminList to ProfileDB | |
| Update ProfileDB with new data from AdminList | |
| Tell admin and AdminList about updates/changes | |
| Handle database interactions for admin documents.| AdminDBConnector|

## DBController
| **Responsibilities**               | **Collaborators**            |
|-------------------------------------|-------------------------------|
| Manage database interactions for specific documents (Entrant, Organizer, Admin). | EntrantController, OrganizerController, AdminController|

## EntrantDBConnector
| **Responsibilities**               | **Collaborators**            |
|-------------------------------------|-------------------------------|
| Connects to the Entrant documents in the Firebase database. | EntrantController|

## OrganizerDBConnector
| **Responsibilities**               | **Collaborators**            |
|-------------------------------------|-------------------------------|
| Connects to the Organizer documents in the Firebase database. | OrganizerController|

## AdminDBConnector
| **Responsibilities**               | **Collaborators**            |
|-------------------------------------|-------------------------------|
| Connects to the Admin documents in the Firebase database. | AdminController|


# Event

## Event
| **Responsibilities**               | **Collaborators**            |
|-------------------------------------|-------------------------------|
| Store event and facility information including event posters | |

## EventUserActivity
| **Responsibilities**               | **Collaborators**            |
|-------------------------------------|-------------------------------|
| Show event data to the user | EventController |
| Allow entrants to register into the waiting list | WaitlistController |
| Allow selected entrants to accept an event invitation | Event |
| | LotterySystem |

## EventOrganizerActivity
| **Responsibilities**               | **Collaborators**            |
|-------------------------------------|-------------------------------|
| Show event data to the organizer | EventController |
| Allow organizer to create/edit events | |
| Allow organizer to access the QR code generator for this event | QRCode |

## EventController
| **Responsibilities**               | **Collaborators**            |
|-------------------------------------|-------------------------------|
| Store a list of all events in EventList | EventDB |
| Get all event data from EventDB | EventUserActivity |
| Tell EventDB to delete an event | EventOrganizerActivity |
| Send updated event data from EventList to EventDB | Event |
| Update EventDB with new data from EventList | |
| Tell Event and EventList about updates/changes | |

## EventDBConnector
| **Responsibilities**               | **Collaborators**            |
|-------------------------------------|-------------------------------|
| Connects to the EventDB Firebase database | EventDB |

## EventDB
| **Responsibilities**               | **Collaborators**            |
|-------------------------------------|-------------------------------|
| CRUD events in the Firebase database | EventController |
| | Event |

# WaitList

## WaitList
| **Responsibilities**               | **Collaborators**            |
|-------------------------------------|-------------------------------|
| Maintain a record for events of entrants who are:  enrolled in the event, have cancelled, and those on the waiting list to enroll| Event |

## WaitListController
| **Responsibilities**               | **Collaborators**            |
|-------------------------------------|-------------------------------|
|adds/removes/updates members from the waiting list, notifies the DB to reflect the changes after doing so|WaitListDB, Waitlist|
|displays a list of entrants inside of the waitlist| waitlist|

## WaitListDB
| **Responsibilities**               | **Collaborators**            |
|-------------------------------------|-------------------------------|
|Stores the enrolled, cancelled and waitlisted individuals for each given event in the respective database document| WaitList
|add/remove/update enrolled entrants from the list of enrolled entrants from the waitlist in the respective database document| WaitlistController
|add/remove/update cancelled entrants from the list of cancelled entrants in the respective database document| WaitlistController, Waitlist
|add/remove/update members inside of the waitlisted entrants in the respective database document| WaitlistController, Waitlist

## WaitListDBConnector
| **Responsibilities**               | **Collaborators**            |
|-------------------------------------|-------------------------------|
| connects to the WaitList document in the Firebase database| WaitlistDB

# RegistrationPage

## RegistrationPageActivity
| **Responsibilities**               | **Collaborators**            |
|-------------------------------------|-------------------------------|
| Display a registration form for new users (name, email, phone, password, etc.).| User, Entrant|
|  Handle registration logic and redirect to profile page upon successful registration.| RegistrationController|
|Update user-entered values when users modify inputs in the form fields.| User|

## RegistrationController
| **Responsibilities**               | **Collaborators**            |
|-------------------------------------|-------------------------------|
| Manage form validation, data submission, and interaction with the User model.| User|
|Handle successful registration and user redirection to the profile page.| RegistrationPageActivity|

# FacilityProfile
| **Responsibilities**               | **Collaborators**            |
|-------------------------------------|-------------------------------|
| Store facility information, including location, events, photo | Organizer, Event    |

# NotificationCentre
| **Responsibilities**               | **Collaborators**            |
|-------------------------------------|-------------------------------|
| Send notifications to entrants, Notify entrants about lottery outcomes | Entrant, WaitingList, Organizer, LotterySystem|

# QRCode

## QRCode
| **Responsibilities**               | **Collaborators**            |
|-------------------------------------|-------------------------------|
| Holds image data of a generated QR code | |
| Stores a list of the QR code hash data||

## QRCodeUserActivity
| **Responsibilities**               | **Collaborators**            |
|-------------------------------------|-------------------------------|
| Allow user to scan a QR code | EntrantActivity |
| Redirect user to event activity page on successful scan | EventUserActivity |

## QRCodeOrganizerActivity
| **Responsibilities**               | **Collaborators**            |
|-------------------------------------|-------------------------------|
| Generate QR codes for events | EventOrganizerActivity |
| Store generated QR codes in the QR code database | QRCodeController |

## QRCodeDB
| **Responsibilities**               | **Collaborators**            |
|-------------------------------------|-------------------------------|
|stores the hash data for each created QR code in the respective Firebase database document| QRCode, QRCodeController
|adds newly created QR code hash data to the respective Firebase database document| QRCode, QRCodeController
|deletes QR code hashed data from the respective Firebase database document| QRCodeController

## QRCodeController
| **Responsibilities**               | **Collaborators**            |
|-------------------------------------|-------------------------------|
|Adds the QR code hash data to the list of QRCode hash data, notifies the DB to be updated after doing so| QRCodeDb
|Deletes QR code has data from the list of QRCode hash data, notifies the DB to be updated after doing so| QRCodeDb



## QRCodeDBConnector
| **Responsibilities**               | **Collaborators**            |
|-------------------------------------|-------------------------------|
| connects to the QR Code document in the Firebase database| QRCodeDb |


# LotterySystem
| **Responsibilities**               | **Collaborators**            |
|-------------------------------------|-------------------------------|
| Randomly select entrants from waiting list, Manage replacements when participant cancels  | Event, WaitingList, NotificationCentre |








