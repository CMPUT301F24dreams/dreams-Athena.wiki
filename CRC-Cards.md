

# ProfileActivity
| **Responsibilities**               | **Collaborators**            |
|-------------------------------------|-------------------------------|
| allows users of different categories and privileges to view, edit or delete their profile information| Entrant, Admin, Organizer|


# User
| **Responsibilities**      | **Collaborators**            |
|---------------------------|------------------------------|
|Parent class which represent a general user of the application| Entrant, Admin, Organizer|


# Entrant
| **Responsibilities**               | **Collaborators**            |
|-------------------------------------|-------------------------------|
| Join/Leave waiting lists, Provide/Update  personal information (name, email, phone, profile picture), Receive notifications for lottery results, Accept or decline invitations for events, View event details via QR code| Event, Profile, NotificationCentre    |
|extends the User class| User|

# Organizer
| **Responsibilities**               | **Collaborators**            |
|-------------------------------------|-------------------------------|
| Create/Manage new events and facility profile, Upload event posters, View waiting lists and manage entrants, Send notifications to entrants, Draw entrants from the waiting list and replace cancelled entrants  | Event, WaitingList, NotificationCentre, LotterySystem    |
|extends the User class| User|


# Admin
| **Responsibilities**               | **Collaborators**            |
|-------------------------------------|-------------------------------|
| Remove events, profiles, images, QR code data and facilities, Browse events, profiles, and images| Event, Profile    |
|extends the User class| User|


# Event
| **Responsibilities**               | **Collaborators**            |
|-------------------------------------|-------------------------------|
| Store event and facility information including event posters, Provide event data through QR codes, allow entrants to register through the waiting list| Organizer, QRCode, Event, WaitingList    |

# WaitingList

## WaitingList
| **Responsibilities**               | **Collaborators**            |
|-------------------------------------|-------------------------------|
| Maintain a record of entrants who are enrolled in the event, those who have cancelled, and those on the waiting list| Event, Entrant, 
NotificationCentre, Organizer  |

## WaitingListController
| **Responsibilities**               | **Collaborators**            |
|-------------------------------------|-------------------------------|
|adds/removes members from the waiting list|WaitingListDB|
|||
|||









# UserProfile
| **Responsibilities**               | **Collaborators**            |
|-------------------------------------|-------------------------------|
| Store entrant's personal information such as name, email, phone and profile picture | Entrant    |

# FacilityProfile
| **Responsibilities**               | **Collaborators**            |
|-------------------------------------|-------------------------------|
| Store facility information, including location, events, photo | Organizer, Event    |

# NotificationCentre
| **Responsibilities**               | **Collaborators**            |
|-------------------------------------|-------------------------------|
| Send notifications to entrants, Notify entrants about lottery outcomes | Entrant, WaitingList, Organizer, LotterySystem|

# QRCode
| **Responsibilities**               | **Collaborators**            |
|-------------------------------------|-------------------------------|
| Generate QR codes for events, Provide event details upon QR code scan | Entrant, Event|

# LotterySystem
| **Responsibilities**               | **Collaborators**            |
|-------------------------------------|-------------------------------|
| Randomly select entrants from waiting list, Manage replacements when participant cancels  | Event, WaitingList, NotificationCentre |








