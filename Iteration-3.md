## Goals
Develop a feature-rich messenger application with RabbitMQ integration, allowing real-time communication, contact management, event organization, survey creation and management, and a visually appealing interface.

## Completed Items
- move event invites for passed events to new dataGridView
- create survey
- add a minimum of two options for the survey
- view/edit the survey and delete the survey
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
- Search message
- Forward message
- Add images to messages feature

## Test Report
We tested the methods in the controllers, in order to ensure that both the controller methods, as well as their associated DAL methods worked according to expectations.
The classes that were tested are as follows:
- BlockedController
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
https://github.com/magedassaduwg/projectII/blob/main/Group2_Iteration3.zip

## Known Bugs - Iteration 3


## Future Issues - Iteration 3
- voice chat
- group calls
- posts on user profile