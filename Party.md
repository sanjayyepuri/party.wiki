Party is the application that I use to manage parties. The goal is creating a bespoke experience for parties I host. It will handle:

* Managing a guest book
* Sending invitations and enabling guests to RSVP

***

## Party Data Model
The data model will consist of a Guest Book and Party. The Guest Book will contain a list of guests and their contact information. The Party will contain the details of the party, such as the date, time, and location. The Party will also contain RSVPs for the invited guests.

### RSVP User Experience
1. Guest will open a unique link to the party
2. The will enter their phone number
3. They will receive a text message with one time password
4. They will enter the OTP to manage their RSVP

The initial registration of a guest will be done by the host. The host will enter the guest's name and phone number. The guest will receive a text message with a unique link to the party. Each party will have it's own link.

### Guest and Party Management
The host will manage the guest list and party details via a separate interface. They will be able to add and modify guest entries as well as update party details.

When a new party is created the host will be able to send invitations to guests via text message. The text messages will be sent once the party is published as well as if any guests are added subsequently.


## Data Model

### Guest Book
The guest book will consist of a collection of guests. Each guest will have the following fields:
- Name
- Phone Number

### Party
The party will contains the details of the party and the invited guests. Each party will have the following fields:
- Date
- Location
- Description
- RSVPs -- This is a collection of guests who have RSVPed to the party. Each RSVP will have the following fields:
  - Guest
  - RSVP Status
  - RSVP Time
  - Additional Guest Count
