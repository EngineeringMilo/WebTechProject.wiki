# Implemented Roles

For the website we implemented three roles. 

* Guest
* User
* Admin

## Guest

This is the most basic role. This doesn't require the user of the site to login. In guest mode you're able to view all the events on the platform and share them.

## User

This is for people who have made an account and are logged in. When logged in a user can find events, just like in guest mode, create events and join them. When an event is created it will show up on the home page, people will be able to join it and the creator will be able to edit it/delete it.

As mentioned before the user can also join events, these events will be displayed in their profile.

A user will have to be a approved by an admin before they can join or make events. This is a safety measure to counter people with bad intentions on the site.

## Admin

This a special role given by the creator of the site. These accounts are able to view all the users (so not other admins) in the database. They are able to modify users, their events and can delete them too (this will delete all their created events too).