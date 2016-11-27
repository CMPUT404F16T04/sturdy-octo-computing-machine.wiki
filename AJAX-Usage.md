### Profile Page
![Profile Page](http://i.imgur.com/PFm5FR1.png)

When viewing another author's page, a button will be displayed in the top right corner that allows the user to perform a follow/friend action if the author has no relationship with the profile author.

When the button is clicked, an ajax request is sent to update the relationship state. Upon success, the appropriate status (following, friend request sent) will be displayed as read-only text.

### Manage Friends and Manage Who I Am Following
![Manage Friends](http://i.imgur.com/PcmvFFd.png)

Ajax requests are sent each time a button is clicked to update the relationship.

_Manage Friends:_ When the Delete button is selected, an ajax request is sent. Upon success, the author's row is removed from the table.

_Manage Who I Am Following:_ When the Unfollow button is selected, an ajax request is sent. Upon success, the author's row is removed from the table.

### Pending Friend Requests
![Friend Requests](http://i.imgur.com/c69wcCd.png)

When a friend request is accepted or declined, an ajax request is sent. Upon success, the friend request is no longer displayed on the page.