## Features:
1. Authentication
2. Search a list of users
3. Request a user to enter a matched room
4. Enter a matching room and view a list of places to eat
5. Match the food choices of the users
6. Messaging option
7. Deep-link to order take out
8. Uses search radius for list of restaurants in local area

## API calls:

|Name|Method|Description|
|----|------|-----------|
|users|GET|Returns a list of users (email)|
|places|GET|Returns a list of restaurants. This will be hard-coded for now, but eventually, we want an API.|
|auth|GET|Authenticates the user via Google & JWT|
|requestMatch|POST|Creates a matched room where two users can pick the places to eat.|
|decide|POST|Sends an item with choices they neglected|

## Postgres
https://dbdiagram.io/d/5e78100c4495b02c3b889c10

## Redis
