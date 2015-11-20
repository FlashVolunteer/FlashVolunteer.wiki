# Technologies
This a Ruby on Rails site hosted on Heroku using a MySQL database as the back-end.

A full list of technologies is listed in the Gemfile.

### GeoSpatial Support
GeoSpatial support was added through the use of RGeo & the activerecord-mysql2spatial-adapter.  MySQL is a hard-requirement for the features, and several GeoSpatial queries are hard-coded for MySQL.  This was to make things simple, and I couldn't find a suitable solution for postgresql that was available to be hosted on Heroku for a reasonable cost.

When an event is created, a query is sent to Google to do reverse-lookup of the address to a lat/long.  This is then saved & cached in the database so it can be later displayed on a Google map.

Zillow neighborhood data was used to pre-populate neighborhood boundaries.  While this data is old (~5+ years by now), it fit our needs.  When investigating other neighborhood data options, there was no "free" or "cheap" alternative.  Every other solution was outside the budget of our organization.

Flash Volunteer works in the top 50 cities in the US.  In the code, this is referred to as 'hubs'.  They are really just anchor points & a hard-coded list of places where we have neighborhood data & want to provide a personalized experience by having a top-level URL (http://flashvolunteer.org/seattle).  Other than that, there is nothing special about them.  We display events within so many miles (configurable) when you visit a top-level URL.

### Account Management
Devise is used to manage most of the account features, with using the Google and Facebook add-ins.  Users are key'd off of their e-mail address.  If I could redo this, I would not have made the e-mail address a primary key - there are several OAUTH providers which may not provide an e-mail address as part of the payload, and it would take a large amount of work to change this (i.e. I'm looking at you, Twitter).

### Hosted on Heroku
Heroku provides an easy way to deploy to production - just git push.  The site can easily be brought up on other instances - such as how http://latest.flashvolunteer.org works.

There are a few Heroku add-ons that are used:
* Papertrail - Save logs for investigation
* New Relic - View site health
* ClearDB MySQL - Cheap hosting of a MySQL database
* SendGrid - Send e-mail notifications

In total, Heroku hosting costs are <$50 / month.

### Configuration
(Find & Explain what parts are configurable)

### Role-Based Access Control
Several features of the site are gated by role-based access control using CanCan.  The most obvious gate is whether or not a user is in the "Admin" role.

Roles are used to gate viewing details of events for affiliates.

Other subtle rules are followed for event editing.

Everything can be seen in the Ability.rb file.

### iPhone App
The iPhone app is basically defunct and doesn't work.  This was contracted out to a 3rd party to create, as nobody on the team had expertise in writing iPhone apps.  There are a few features available, but the back-end web service has likely changed so much that the app doesn't work very well.