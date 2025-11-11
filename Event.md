# This page will explain the layout in more detail

## Creation

When a user is logged in they will find a _Create an event_ button on their profile page. When clicked the user will be taken to an event creation page where the next details will be need to be filled in.

Required
* Title
* Location (will be geocoded using the OpenRouteService API (more on that later))
* Date
* Target Audience
* price
* Description

Optional
* Promotional video youtube URL (for now only the a youtube is supported)

Most are pretty self explanatory and won't be explained further except for location and the URL field.

With the creation of the event a location is required. When filled in, before storing the address as text, we give it to the OpenRouteService API to geocode the address to return the coordinates of the event. For the promotional URL another check is done. We use a regular expression (regex) to check if the input is actually a valid YouTube video, if not _null_ will be saved in the document.

## Display

When an event is opened, either from the list in the home page or the map, the event is displayed in great detail. On this page you'll find the previous filled in fields in a pretty way.

When the cookies aren't accepted the user won't be able to see the iframe containing the embedded YouTube video.