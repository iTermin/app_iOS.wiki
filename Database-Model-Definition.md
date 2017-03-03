### Non Relational Database
Termin has a Database Non Relational in Firebase platform. The databases defines two collections of data, the users and meetings information.

The _**users**_ collection saves information like email, name, photo, also particular information about his residence like country, timezone, etc. In other hand, this collection has information about his meetings, which it divides:
* Current Meeting: meeting that is not yet confirmed for its creation and the user continues editing in the application.
* Active Meetings: meeting(s) that has been created and shared with the respective guest(s), or has a valid date.
* Inactive Meetings: meeting(s) that has been canceled/removed or has a invalid date.

For example: 

![](https://github.com/iTermin/app_iOS/blob/github/%231_README-Wiki/images/usersModel.png)

The _**meetings**_ collection saves information about guests, and detail's information about the meeting like date, name, notifications that have been activated by the creator/user, for example:

![](https://github.com/iTermin/app_iOS/blob/github/%231_README-Wiki/images/meetingsModel.png)