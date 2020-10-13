# Backend APIs

This page contains a brief summary of all the APIs we have created and are used in the frontend to fetch data, as well as update our cloud-hosted database. 

## /api/signin

This is the endpoint which validates a user who is signing in to the platform. The API returns cookie data as well. This cookie is stored on a user's system for a period of 30 days and will allow the user to sign in automatically without having to enter their credentials repeatedly. 


## /api/signup

This endpoint is used to update the database and add a new user. Users can enter their name, email, username, communication details like gmail, GitHub ids, etc. 

## /api/get_profile

Once a mentor has signed it, to fetch all details of a user, along with all Curations related with that user, this API is called. 

## /api/get_topic

For regular users who are searching for resources, this API fetches Curation by topic. For example, if a user wants curations on the topic `flutter`, they can type in flutter in the search bar, and the API will return all curations with that topic along with the details of the author. 

## /api/all_curations

This API fetches a list of all the Curations present in the database. 

## /api/all_mentors

This API fetches a list of all the mentors who have signed up on the platform. 

## /api/add_curation

This API is used when mentors need to add a new curation. Mentors can add details such as topic, resources like books, articles, courses, videos, etc. A mentor can have any number of curations. 