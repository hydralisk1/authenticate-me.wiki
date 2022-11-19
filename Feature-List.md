## User Authentication

* New users can create an account with first name, last name, username, email address and password.
* When users put invalid data, they'll get informed about validations, and they can't submit before meeting criteria.
* New users without an account can log in as demo users. For testing, this web application provides two demo users.
* Existing users can log into their account.

## Groups

* Users can see all groups.
* Users can join groups organized by others and organize new groups.
* Users can see groups organized and joined by themselves.
* Organizers can modify and close groups.
* Group organizers can upload and remove group images.
* Group organizers can add venues.

## Events

* Users can see all events.
* Group organizers can create and close events.
* Groups must have one venue at least to create events. If not, the organizers trying to create events will be redirected to group settings page for adding venues.

## Calendar

* Users can see calendar at home page.
* Today will be pointed by gray circle background.
* Users can change month.

## Multi-language Support

* This web application supports English and Korean.
* Users can set their preferred language before they log in.

## Google Maps API

* Users can set their location automatically when they create groups.
* For adding venues, this web application will receive latitude and longitude from Google Geocoding API based on address users put.
* Users can see maps on event detail page and on group settings page.