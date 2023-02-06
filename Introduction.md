Welcome to the SpringPlayground wiki!

This project was created with the intention of self learning and showcasing what I learn.

For now, this is what it does, it has an API to register yourself as a user where in you provide your:
1. username
2. city name
3. password

Then there is an API that connects to `openweatherapi` for getting your city coordinates from their DB.
I've implemented a redis caching layer so that coordinates can be cached forever since it would never change.

Next up would be implementing spring security to avoid passing in user id to the /coordinates API and also to make it accessible only to the users who have signed up for.
