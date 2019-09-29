## MVP's and Milestones for SafeWalk

SafeWalk is a route generating application that is designed to avoid areas with high crime. In it, a user should be able to enter two locations, a start and an end, and SafeWalk should generate a route based off of the history of crimes. The user should have a choice of whether to take a safe walking route, or take the fastest route, if they are in a hurry. The user should also be able to visualize the crime in the area by toggling a heat map of past crimes. Further, upon close zoom, a user should be able to click on a locus to show a more detailed view of the crime history of the area.

1. Creating a Node Graph based on Intersection - 2 days
    * Using data from past crimes and location data.
    * A node graph should be generated, connecting each intersection to adjacent intersections.
    * A crime rating should be created to categorize and rate crime.
    * Crime data should be parsed per intersection and crime rating and frequency should be used to generate a crime score for every node in the graph.
    * Data should be input into MongoDB.

2. Algorithms - 1 day
    * Alter Dijsktra's algorithm to incorporate crime data.
    * Backend algorithms that generate the costs of traveling to different intersections.
    * Pathfinding algorithms that generate the best routes based on the desired speed/safety.

5. User Input - 1 day
    * A user should be able to input two locations, start and end.
    * Similar to Google maps, there should be autofill.

4. Displaying a Map and Routes - 1 day
    * Using Mapbox, render a map of the designed area (financial district San Francisco).
    * Using the routes generated from the backend, generate different routes.
    * Allow a user to choose between generated routes.

5. Display Route Information - 1 day
    * When a route is selected, only display information on that route.
    * Display turn by turn information.
    * Display distance and estimated time.
    * Allow user to cancel the route.

6. Hosted On Heroku

7. Production Level Readme
    * A description of the app
    * Screenshots of the app
    * Code snippets, one of backend, one of front end
    * Links to all contributor Githubs

8. BONUS: Heatmap - 1 days
    * Allow user to toggle a heat map related to crime on the map.

9. BONUS: Location Information - 1 day
    * Allow user to zoom in on an intersection and see information regarding the crime statistics.

10. BONUS: Current Location Tracking - 3 days
    * Track the current user location.
    * Update turn by turn based on user location.
    * Update route information based on how much the user has traveled.

11. BONUS: Filter based on time of day, day of week, time of year, season, weather - 999 days
    * No.