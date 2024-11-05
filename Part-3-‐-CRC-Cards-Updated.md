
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
| Contains waiting list of entrants                  | User          |
| Choose number of entrants to be invited to sign up | Firebase      |
| Send notifications automatically                   |               |

### Event
|            Responsibilities              | Collaborators |
|------------------------------------------|---------------|
| describes event occuring at a facility   | User          |
| Contains information about each event    | |


## Databases

### EventDB
|                        Responsibilities                        | Collaborators |
|----------------------------------------------------------------|---------------|
| Store event detail, user info, pool waiting list               | Event         |
| Retrieve even details, user info, pool waiting list            | User          |
| Monitor dp updates (event updates, user updates, pool updates) | Pool          |
|                                                                | Firebase |

### UsersDB
|        Responsibilities          | Collaborators |
|----------------------------------|---------------|
| Contains information about user  |  User         |
| | Firebase |


### Firebase
|            Responsibilities              | Collaborators |
|------------------------------------------|---------------|
| stores a collection of users | |
| each user entry contains all information about a user | |
| stores collection of events | |


## Miscellaneous

### Notification
|        Responsibilities         | Collaborators |
|---------------------------------|---------------|
| Text Description                | user          |
| Sends based on user preference  | EventDB       |

### QRCode
|              Responsibilities              | Collaborators |
|--------------------------------------------|---------------|
| generate QR code                           | Event         |
| Allow user to scan QR to view / join event | User          |

### Geolocation
|              Responsibilities              | Collaborators |
|--------------------------------------------|---------------|
| Verify location of where users join        | User          |
| display location on map                    | Event         |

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
| describes event occuring at a facility   | User          |
| contains relevent info (start time etc)  | |


## Miscellaneous

### Notification
|        Responsibilities         | Collaborators |
|---------------------------------|---------------|
| Text Description                | User          |
| Sends based on user preference  | EventDB       |

### QRCode
|              Responsibilities              | Collaborators |
|--------------------------------------------|---------------|
| generate QR code                           | Event         |
| Allow user to scan QR to view / join event | User          |

### Geolocation
|              Responsibilities              | Collaborators |
|--------------------------------------------|---------------|
| Verify location of where users join        | user          |
| display location on map                    | Event         |