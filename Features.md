# User Features

## Groups
### Description:
Each user has groups that they are apart of, we will let them have as many groups as they want. Every time they create a new group they are responsible for adding other users to that group.
### Uses:
Groups are the core of managing users by other users. Groups allow you to create Events (Golf outings) for said group and help manage events for that group. When you view the group, you see many different stats for each member of that group.
### Functionality 
A user creates a group by using the "create new group" function on the home page of the site. A window pops up and the user can then define the name of the group, along with the users that he/she wants to request to their group. The user can connect their Facebook or linkedIn friends along with the friends that they have on the website. Once they have successfully completed these steps, the server sends out an email to each person that the user has requested to join the group and they can accept or deny it. 
 
**model info:** `name: groups`; `location: Users.models.user_data`

**fields:** `name: string`; `members: string, csv, emails`; `owner: string, email`;
 
## Tournaments 
**model class info:** `name: tours`; `location: MainWebsite.models` 

**Golf Courses**
