## Goals
Develop a feature-rich messenger application with RabbitMQ integration, allowing real-time communication, contact management, event organization, and a visually appealing interface.

## Completed Items
- Create a RabbitMQ instance in the CloudAMQP cloud
- Initialize RabbitMQ connection in the application
- Create project solution structure and empty templates
- Create a login form
- Create a registration form
- Create a manage contact form
- Create event Add/Edit form
- Create view event invites form
- Create user profile page
- Create message form
- Create consumer for logged in user to receive messages
- Create UI effect when an incoming message is unread

## Test Report
We tested the methods in the controllers, in order to ensure that both the controller methods, as well as their associated DAL methods worked according to expectations.
The classes that were tested are as follows:
- ContactsController
- EventController
- EventResponseController
- MessageController
- RabbitBusController
- UsersController

We used an MSTest project to create unit tests.


## Executable File
https://github.com/magedassaduwg/projectII/blob/main/Group2Iteration1.zip

## Scope Statement - Iteration 2
Enhance the usability of the existing features, add more capabilities for event management, and expand messaging features.

## Initial Issues - Iteration 2
- remember me checkbox on login form
- filter which event invites are displayed by date
- dictate event category
- filter by event category
- create a list of responsibilities event attendees can sign up for
- accept responsibilities from a list for events which a user accepted an invite to
- fix contacts list to sort by date received
- Add Group messages feature
- Add images to messages feature
- Investigate why sometimes the message layout would look odd
- see statistics on how many people accept invites to events
- expanding use of user profile picture
