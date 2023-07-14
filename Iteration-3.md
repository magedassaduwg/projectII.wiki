## Goals
Develop a feature-rich messenger application with RabbitMQ integration, allowing real-time communication, contact management, event organization, and a visually appealing interface.

## Completed Items
- remember me checkbox on login form
- filter which event invites are displayed by date
- dictate event category
- filter by event category
- create a list of responsibilities event attendees can sign up for
- accept responsibilities from a list for events which a user accepted an invite to
- fix contacts list to sort by date received
- Add Group messages feature
- Investigate why sometimes the message layout would look odd
- see statistics on how many people accept invites to events
- expanding use of user profile picture

## Test Report
We tested the methods in the controllers, in order to ensure that both the controller methods, as well as their associated DAL methods worked according to expectations.
The classes that were tested are as follows:
- ContactsController
- EventController
- EventResponseController
- EventResponsibilityController
- GroupMemberController
- MessageController
- RabbitBusController
- SurveyController
- SurveyInviteController
- SurveyOptionController
- SurveyVoteController
- UsersController

We used an MSTest project to create unit tests.



## Executable File
https://github.com/magedassaduwg/projectII/blob/main/Group2Iteration2.zip


## Scope Statement - Iteration 3
Add new features to increase ease of usability, add more capabilities to the user profile, create a survey system for gathering information from contacts.

## Initial Issues - Iteration 3
- move event invites for passed events to new dataGridView
- add a featured event to profile
- create survey
- add minimium two option for the survey
- view/ edit the Survey and delete the survey
- invite contacts to survey
- view surveys invited to
- vote on invited survey
- view survey result
- create friends list on user profile
- allow the creation of new contacts via user profile friends list
- block other users
- Save message TimeStamp in UTC
- Desktop notification
- Receive message notification
- Forward message
- Search message
- Add images to messages feature