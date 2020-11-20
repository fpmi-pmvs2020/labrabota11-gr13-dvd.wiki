System must keep user’s and system data partitially in sqlite database, firebase authentication and go server, provide an interface to select duties on current day and detect user's nearest duty. Also it must provide interface to user's additional data. System must include opportunity to log in and log out, to change password.


## Scenarios:
### Scenario of login the system:
1.	Preconditions: 
Application must be start.
2.	Main scenario:
User enters his login and password, system checks its validity (E-1). If login or password is incorrect, system provides opportunity to try again.
3.	Alternative scenarios:
E-1: Login or password is incorrect. User must repeat enter or log out of the application
E-2: User can log out of the application.
4.	Postconditions:
If login and password are correct, application provides access to the system.
### Scenario of checking data:
1.	Preconditions:
Application must be start, user must be logged in
2.	Main scenario:
User selects main page of the application. System provides opportunity to check the nearest duty of the user and select duties on current day.
3.	Alternative scenarios:
User can log out of the application or select another page.
4.	Postconditions:
Use has full access to the system data.
### Scenario of changing data:
1.	Preconditions:
User must log in the system.
2.	Main scenario:
User selects current day, select a person and an interval he wants to exchange. Another person can accept or deny invitation.
3.	Alternative scenarios:
E-1: There are no rooms in selected hotel. Then system provides opportunity to select another hotel.
E-2: There are no routes to destination. Then system provides opportunity to choose another route.
E-3: Reservation is not confirmed. Seeing that user can select another hotel or rooms or route.
4.	Postconditions: 
Data is changed, other users can see updated data.