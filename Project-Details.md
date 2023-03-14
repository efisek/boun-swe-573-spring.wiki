## Table of Contents:

1- Installments

2- Glossary & Terminology

3- Elicitation Questions

4- Requirements

## Installments
1. Python
2. Django
3. PostgreSQL
4. JavaScript
5. React
6. Docker

## Glossary and Terminology
**Admin:** The user role for people who has all authorization to use the admin panel to make changes to the database including deleting glimpses and users, and changing user roles.

**Guest:** A user role is for people who does not log in to the system.

**User:** User describes people who have registered on the website with their valid e-mail and username.

**Post:** Post describes the story that users share in the system.

**Content:** Content describes the stories that users have shared.

**Glimpse:** A glimpse is a collection of data in a certain format that consists of a title, description, URL and category.

**Feed:** The page for list of followed user's glimpses.

**Discover:** The page for list of recommended glimpses for the specific user.


## Elicitation questions
What's the problem or need that this application will address?

## Requirements
### Functional Requirements

#### User Requirements
1. Users should be able to register with an email and a password.
2. Users should be able to log in with the email and password they had registered.
3. Users should be able to change their password using their e-mail address and old password.
4. Users should be able to change their password via a link sent to their registered e-mail by the system.
5. Users should be able to sign out from the system.
6. Users should be able to create their own accounts and fill in their personal information.
7. Users should be able to update their accounts.
8. Users should be able to report inappropriate glimpses and users.
9. Users should be able to set the information in their account to be public or private or draft.
10. Users are able to set their privacy for each glimpse.
11. Users are able to delete their accounts.
12. Users should be able to create, edit and delete glimpses.
13. Users should be able to tag glimpses.
14. Users should be able to select category of glimpse while creating.
15. Users should be able to view the glimpses they created and liked.
16. Users should have draft box to save unfinished glimpses.
17. Users should be able to like or dislike glimpses.
18. Users should be able to add comments to the comment section of the glimpses.
19. Users should be able to edit and delete their comments.
20. Users should be able to follow other users activities.
21. Users should be able to view the glimpses of people they follow.
22. Users should be able to filter the glimpses on the feed by category.
23. Users should be able see recommendations page.
24. Users should be provided with recommendations based on their preferences and restrictions.
25. Users should be able to search for other users or glimpses.
26. Users should have a feed where they can see their daily, weekly activities.
#### System Requirements
1. The system should allow three kind of users to surf: admin, registered, guest.
2. The system should require email confirmation on signup.
3. The system should provide users with a password recovery mechanism.
4. The system should recommend glimpses to users.
5. The system should be available in all languages.
6. The system should have a web application.
7. The system should keep passwords, encrypted in the database.

### Non-Functional Requirements
#### Usability & Performance
1. All pages on the website shall be loaded within 5 seconds for at least %99 of the users.
2. The website shall have the capacity for at least 5.000 logged-in users at any given time.
3. The website must have at least  95% uptime.
4. The application must be scalable enough to support 100.000 visits at the same time while maintaining its optimum performance.
#### Security
1. The password information shall never be visible on any page of the website.
2. The username and password records shall not be viewed or updated by unauthorized users.

