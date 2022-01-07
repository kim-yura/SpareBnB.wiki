SpareBnB, an Airbnb clone, is a website for users to find and offer affordable temporary accommodations for a fee. The website is specifically catered towards budget stays in the form of spare bedrooms.

## 1. User Authentication
* Users can sign up, log in, and log out.
* Users can use a demo log in to try out the site.
* Users will not be able to use certain features without logging in (for example, creating a new Spot, creating a booking for a Spot, and leaving reviews for Spots).
* Authenticated users, after logging in, will be redirected to the homepage with an indication that they have successfully logged in.
* All users, authenticated or unauthenticated, will be directed to the homepage with a splash page and a selection of Spots.

## 2. Hosting on Heroku

## 3. Spots
* All users, authenticated or unauthenticated, will be able to browse through Spots uploaded to the site on the homepage and see the details of each Spot (e.g.: photos, approximate location, reviews).
* Unauthenticated users, upon attempting to interact with the Spot (e.g.: making a booking, leaving a review) will be redirected to a log in modal.
* Authenticated users will be able to interact with a Spot (see below `4. Bookings` and `5. Reviews`).
* Authenticated users will be able to create new Spot listings.
* Authenticated users will be able to edit and delete Spots that they have created.

## 4. Bookings
* Authenticated users will be able to make a booking for a Spot by selecting a date range.
* Authenticated users will not be able to make a booking for a Spot if the chosen dates have already been reserved for another booking.
* Authenticated users will be able to request edits and deletes for bookings they have made (see below `Bonus 2. Messaging`).
* Unauthenticated users will not be able to make bookings; instead, they will be redirected to a log in modal.

## 5. Reviews
* Authenticated users will be able to leave a review for a Spot. This review may contain text, but will always include a score rating out of 5.
* All users, authenticated or unauthenticated, will be able to view reviews for a Spot, including the average score rating out of 5, individual score ratings, and text, if any.

## Bonus 1. Spots Search (by location and availability)

## Bonus 2. Messaging

## Bonus 3. User/Host Profiles

## Bonus 4. AWS Upload

## Bonus 5. Google Maps on search