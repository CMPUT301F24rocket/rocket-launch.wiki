# Product Backlog 

**Risk Level**: low, medium, high
**Story Points**: scale from 1:10, 1 being least challenging and 10 being the most challenging

This backlog is not final, risk level and story points are subject to change as the project continues. 

## Users / Entrants

| User Story Code | User Story Description | Risk Level | Story Points |
|-----------------|------------------------|------------|--------------|
|   US 01.01.01   | As an entrant, I want to join the waiting list for a specific event | low | 2 |
|   US 01.01.02   | As an entrant, I want to unjoin a waiting list for a specific event | low | 2 |
|   US 01.02.01   | as an entrant, I want to provide my personal information such as name, email and optional phone number in the app | low | 2 |
|   US 01.02.02   | As an entrant, I want to update information such as name, email and contact information on my profile | medium | 5 |
|   US 01.03.01   | As an entrant, I want to uploaf a profile picture for a more personalized experience | medium | 3 |
|   US 01.03.02   | As an entrant, I want to remove profile picture if need be | low | 2 |
|   US 01.03.03   | As an entrant, I want my profile profile picture to be deterministically generated from my profile name if I haven't uploaded a profile image | low | 6 |
|   US 01.04.01   | As an entrant, I want to receive notification when chosen from the waiting list (when I "win" the lottery) | medium | 5 |
|   US 01.04.02   | As an entrant, I want to receive notifcation when not chosen from the waiting list (when I "lose" the lottery) | medium | 5 |
|   US 01.04.03   | As an entrant, I want to opt out of receiving notifications from organizers and admin | low | 3 |
|   US 01.05.01   | As an entrant, I want another chance to be chosen from the waiting list if a selected user declines an invitation to sign up | medium | 3 |
|   US 01.05.02   | As an entrant, I want to be able toaccept the invitation to register / sign up when chosen to participate in an event | low | 3 |
|   US 01.05.03   | As an entrant, I want to be able to decline an invitation when chosen to participate in an event | low | 3 |
|   US 01.06.01   | As an entrant, I want to view event details within the app by scanning the promotionbal QR code | low | 3 |
|   US 01.06.02   | As an entrant, I want to be able to sign up for an event by scanning the QR code | medium | 8 |
|   US 01.07.01   | As an entrant, I want to be identified by my device, so that I don't have to use a username and password | high | 8 |
|   US 01.08.01   | As an entrant, I want to be warned before joining a waiting list that requires geolocation | low | 5 |



## Organizers

| User Story Code | User Story Description | Risk Level | Story Points |
|-----------------|------------------------|------------|--------------|
|   US 02.01.01   | As a an organizer I want to create a new event and generate a unique promotional QR code that links to the event description and event poster in the app | low | 7 |
|   US 02.01.02   | As an organizer I want to store hash data of the generated QR code in my database | high | 7 |
|   US 02.01.03   | As an organizer, I want to create and manage my facility profile | medium | 5 |
|   US 02.02.01   | As an organizer I want to view the list of entrants who joined my event waiting list | low | 1 |
|   US 02.02.02   | As an organizer I want to see on a map where entrants joined my event waiting list from | medium | 5 |
|   US 02.02.03   | As an organizer I want to enable or disable the geolocation requirement for my event | medium | 7 |
|   US 02.03.01   | As an organizer I want to OPTIONALLY limit the number of entrants who can join my waiting list | low | 2 |
|   US 02.04.01   | As an organizer I want to upload an event poster to provide visual information to entrants | low | 1 |
|   US 02.04.02   | As an organizer I want to update an event poster to provide visual information to entrants | low | 1 |
|   US 02.05.01   | As an organizer I want to send a notification to chosen entrants to sign up for events | high | 9 |
|   US 02.05.02   | As an organizer I want to set the system to sample a specified number of attendees to register for the event | low | 3 |
|   US 02.05.03   | As an organizer I want to be able to draw a replacement applicant from the pooling system when a previously selected applicant cancels or rejects the invitation | low | 3 |
|   US 02.06.01   | As an organizer I want to view a list of all chosen entrants who are invited to apply | low | 3 |
|   US 02.06.02   | As an organizer I want to see a list of all the canceled entrants | low | 3 |
|   US 02.06.03   | As an organizer I want to see a final list of entrants who enrolled for the event | low | 3 |
|   US 02.06.04   | As an organizer I want to cancel entrants that declined signing up for the event | high | 7 |
|   US 02.07.01   | As an organizer I want to send notifications to all entrants on the waiting list | low | 2 |
|   US 02.07.02   | As an organizer I want to send notifications to all selected entrants | low | 2 |
|   US 02.07.03   | As an organizer I want to send a notification to all canceled entrants | low | 2 |


## Admin
| User Story Code | User Story Description | Risk Level | Story Points |
|-----------------|------------------------|------------|--------------|
|   US 03.01.01   | As an administrator, I want to be able to remove events | high | 9 |
|   US 03.02.01   | As an administrator, I want to be able to remove profiles | high | 9 |
|   US 03.03.01   | As an administrator, I want to be able to remove images | medium | 4 |
|   US 03.03.02   | As an administrator, I want to be able to remove hashed QR code data | low | 2 |
|   US 03.04.01   | As an administrator, I want to be able to browse events | low | 2 |
|   US 03.05.01   | As an administrator, I want to be able to browse profiles | low | 2 |
|   US 03.06.01   | As an administrator, I want to be able to browse images | high | 7 |
|   US 03.07.01   | As an administrator I want to remove facilities that violate app policy | high | 10 |