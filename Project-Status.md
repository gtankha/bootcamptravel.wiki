The app is about 90% complete (as of Wednesday September 9th, 2020) and satisfies all the requirements (listed above) as follows:
1. It uses 3 server-side API's, 2 of which return data in JSON format:
    1. Rapid API for hotels (JSON) - 2 different fetch requests are sent to access hotel information: https://hotels4.p.rapidapi.com/locations/search
    2. Amadeus API for flights search (JSON): https://test.api.amadeus.com/v2/shopping/flight-offers
    3. Airhex API for airline carrier logos: https://content.airhex.com/content/logos/airlines
2. It uses UI Kit framework for styling (CSS).
3. It uses localStorage to store the user's favorite search items.
4. It is responsive, designed mobile-first using UI Kit.
5. It meets good coding standards, such as:
    1. HTML and Javascript code has been validated on 3rd party apps.
    2. ESLint was used for indentation, linting, and to verify that code is free from errors that stop it from linting (https://validator.w3.org and http://beautifytools.com/javascript-validator.php).
    3. *camelCase* and relevant terms were used for naming variables and functions.
    4. Scoping has been taken into consideration.
    5. `let` and `const` were often used instead of `var` for memory, hoisting and scoping purposes.
    6. Comments are abundant to divide the code into identifiable sections, and to provide clarity on what the code does.
    7. Git and GitHub were used for version control.
    8. *Issues* and *Projects* were used on GitHub to improve workflow.
6. No alerts, confirms, or prompts were used.
7. It is deployed on GitHub Pages at https://gtankha.github.io/bootcamptravel.
8. It is interactive as such:
    1. For hotels search:
        1. User enters the destination, check-in, check-out dates, and chooses either 1 or 2 adults for hotels search (default is 1).
        2. User can sort hotels search results by price or rating.
        3. User can save a search result item as a favorite. (It is stored in localStorage)
        4. Favorites are stored in localStorage and loaded at revisit & refresh.
    2. For flights search:
        1. User enters departure airport code and date, arrival airport code and return date (for roundtrip flights), travel class (optional) and chooses either 1 or 2 adults for flights search (default is 1).
        2. User can sort flights search results by price, departure time or arrival time.
        3. User can save a search item as a favorite. (It is stored in localStorage)
        4. Favorites are stored in localStorage and loaded at revisit & refresh.