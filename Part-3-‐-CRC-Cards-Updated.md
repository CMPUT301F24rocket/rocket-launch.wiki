
### User
|        Responsibilities             | Collaborators |
|-------------------------------------|---------------|
| contains information about the user | UsersDB       |
| Role                                | Pool          |
| edit user information               | QRCode        |
| edit notification preferences       | EventLotteryDB|
| remove / edit profile picture       | Event         |
| if entrant: | |
| - recieve notifcation on lottry win / loss |                |
| - accept / decline invitation              |                |
| - scan qr code to view / join event        |                |
| - create / login with device ID            |                |
| if organizer: | |
| - list of entrants and accepted / declined | |
| - send notifications to entrants | |
| - make new events (includes qr code) | |
| - upload event poster | |
| - draw users from pool | |
| if admin: | |
| - Remove Event | |
| - Remove user (entrant or organizer) and select data | |
| - view list of all images / profiles | |


## Event classes

### Pool 
|                    Responsibilities                | Collaborators |
|----------------------------------------------------|---------------|
| Contains waiting list of entrants                  | Entrant       |
| Choose number of entrants to be invited to sign up | Firebase      |
| Send notifications automatically                   |               |

### Event
|            Responsibilities              | Collaborators |
|------------------------------------------|---------------|
| describes event occuring at a facility   | Organizer     |
| Event name                               |               |
| Start Time                               |               |
| End time                                 |               |
| Event Description                        |               |
| Number of participants                   |               |
| Photo of event location                  |               |



## Databases

### EventDB
|                        Responsibilities                        | Collaborators |
|----------------------------------------------------------------|---------------|
| Store event detail, user info, pool waiting list               | Event         |
| Retrieve even details, user info, pool waiting list            | Entrant       |
| Monitor dp updates (event updates, user updates, pool updates) | Pool          |

### UsersDB
|        Responsibilities          | Collaborators |
|----------------------------------|---------------|
| UserID                           | User          |
| Name                             |               |
| Email                            |               |
| Location                         |               |
| Device ID                        |               |
| Role (entrant, organizer, admin) |               |
| EventsJoined                     |               |
| EventsCreated (only organizer)   |               |
| facility photo (only organizer)  |               |
| profile photo (entrant)          |               |
| Notification Preferences         |               |

### FirebaseDB
|        Responsibilities          | Collaborators |
|----------------------------------|---------------|
|

## Miscellaneous

### Notification
|        Responsibilities         | Collaborators |
|---------------------------------|---------------|
| Text Description                | Entrant       |
| Sends based on user preference  | EventDB       |

### QRCode
|              Responsibilities              | Collaborators |
|--------------------------------------------|---------------|
| generate QR code                           | Event         |
| Allow user to scan QR to view / join event | Entrant       |

### Geolocation
|              Responsibilities              | Collaborators |
|--------------------------------------------|---------------|
| Verify location of where users join        | Entrant       |
| display location on map                    | Event         |
## Users

### User
|        Responsibilities          | Collaborators |
|----------------------------------|---------------|
| UsserID                          | Entrant       |
| Name                             | Organizer     |
| Email                            | Admin         |
| Location                         | UsersDB       |
| Profile Photo                    |               |
| Role                             |               |
| Notification preferences         |               |
| edit user information            |               |
| edit notification preferences    |               |
| remove / edit profile picture    |               |

### Entrant
|            Responsibilities              | Collaborators  |
|------------------------------------------|----------------|
| Entrant name                             | Pool           |
| email                                    | EventLotteryDB |
| Location                                 | QRCode         |
| Profile Photo                            | User           |
| Enrolled events                          |                |
| Notification List                        |                |
| join / unjoin a pool                     |                |
| edit personal information                |                |
| upload, edit, remove profile photo       |                |
| recieve notifcation on lottry win / loss |                |
| accept / decline invitation              |                |
| scan qr code to view / join event        |                |
| create / login with device ID            |                |

### Organizer
|                Responsibilities                   | Collaborators |
|---------------------------------------------------|---------------|
| List of entrants in pool                          | QRCode        |
| List of accepted entrants                         | Pool          |
| List of Declined entrants                         | Event         |
| View map of where entrants joined from            |               |
| send notification to chose entrants               |               |
| send notification to all entrants on waiting list |               |
| send notification to all cancelled entrants       |               |
| send notification to all selected entrants        |               |
| generate and control new events                   |               |
| generate QR code for event                        |               |
| control pool size                                 |               |
| set deadline / draw date                          |               |
| upload, edit event poster                         |               |
| Draw specified number of entrants from pool       |               |
| Draw replacement if entrant declines invitation   |               |
| Remove Entrants from pool                         |               |

### Admin
|                Responsibilities                   | Collaborators |
|---------------------------------------------------|---------------|
| Remove event                                      | Event         |
| view list of all events                           | User          |
| remove organizers that violate app policies       | QRCode        |
| remove users that violate app policies            | Organizer     |
| view list of all profiles                         |               |
| browse list of all images                         |               |
| remove event images if they violate app policies  |               |
| remove user profile photo if it violates policies |               |
| remove QR code data associated with events        |               |



## Event classes

### Pool 
|                    Responsibilities                | Collaborators |
|----------------------------------------------------|---------------|
| Contains waiting list of entrants                  | Entrant       |
| Choose number of entrants to be invited to sign up | Firebase      |
| Send notifications automaticall                    |               |

### Event
|            Responsibilities              | Collaborators |
|------------------------------------------|---------------|
| describes event occuring at a facility   | Organizer     |
| Event name                               |               |
| Start Time                               |               |
| End time                                 |               |
| Event Description                        |               |
| Number of participants                   |               |
| Photo of event location                  |               |



## Databases

### EventDB
|                        Responsibilities                        | Collaborators |
|----------------------------------------------------------------|---------------|
| Store event detail, user info, pool waiting list               | Event         |
| Retrieve even details, user info, pool waiting list            | Entrant       |
| Monitor dp updates (event updates, user updates, pool updates) | Pool          |

### UsersDB
|        Responsibilities          | Collaborators |
|----------------------------------|---------------|
| UserID                           | User          |
| Name                             |               |
| Email                            |               |
| Location                         |               |
| Device ID                        |               |
| Role (entrant, organizer, admin) |               |
| EventsJoined                     |               |
| EventsCreated (only organizer)   |               |
| facility photo (only organizer)  |               |
| profile photo (entrant)          |               |
| Notification Preferences         |               |



## Miscellaneous

### Notification
|        Responsibilities         | Collaborators |
|---------------------------------|---------------|
| Text Description                | Entrant       |
| Sends based on user preference  | EventDB       |

### QRCode
|              Responsibilities              | Collaborators |
|--------------------------------------------|---------------|
| generate QR code                           | Event         |
| Allow user to scan QR to view / join event | Entrant       |

### Geolocation
|              Responsibilities              | Collaborators |
|--------------------------------------------|---------------|
| Verify location of where users join        | Entrant       |
| display location on map                    | Event         |