## HTML
* GET / StaticPagesController#root
## API Endpoints
### users
* GET /api/users/ - return multiple user for search
* POST /api/users/ - sign up
### session
* POST /api/session/ - log in
* DELETE /api/session/ - log out
### friends
* GET api/friends/ - fetches all friends
* POST api/friends/ - creates a new friend
* DELETE api/friends/:friend_id - removes a friend
### groups
* GET api/groups/ - fetches all groups
* GET api/groups/:group_id - fetches one group
* POST api/groups/ - create a new group
* PATCH api/groups/:group_id - update group
* DELETE api/groups/:group_id - delete group
### bills
* GET api/bills/ - fetches all bills
* GET api/bills/:bills_id - fetches single bill 
* POST api/bills/ - create new bill
* PATCH api/bills/:bills_id - update bill
* DELETE api/bills/:bills_id - remove bill
