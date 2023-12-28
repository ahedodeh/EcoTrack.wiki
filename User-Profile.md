
### The User Profiles feature in EcoTrack empowers users to create and oversee their profiles, allowing them to monitor their environmental contributions and interests. 

### So we made 6 Apies to achieve this:
  **1. Create account (POST /):** users are required to provide essential information, including a unique username, email address, and password, all of which are mandatory for account creation. Additionally, users have the option to include their interests and location, although these fields are marked as optional. 


<p align="center">
  <b>Create a new user:</b><br>
  <img src="https://github.com/ahedodeh/EcoTrack/assets/101245228/ac5c8181-57aa-43fa-8b37-de36e68756c8" alt="Create 2" width="500">
</p>

<p align="center">
  <b>If the user exists:</b><br>
  <img src="https://github.com/ahedodeh/EcoTrack/assets/101245228/f03c2595-7ab2-4fac-a452-c624430e5b5b" alt="Create 1" width="500">
</p>

<p align="center">
  <b>If all required fields are not present:</b><br>
  <img src="https://github.com/ahedodeh/EcoTrack/assets/101245228/881f88a7-1a0c-46ca-a5d0-fab193c6c60f" alt="Create 3" width="500">
</p>

 **2. Log in (POST /login):** Once logged in, users gain the ability to edit, search, and utilize all aspects of the application. To enhance security, EcoTrack utilizes token-based authentication. After successful registration or login, the user is issued a token.With a valid token, users can authenticate themselves and access all features and functions within the application.


<p align="center">
  <b>Valid log in:</b><br>
  <img src="https://github.com/ahedodeh/EcoTrack/assets/101245228/e57355c5-b72c-4101-9a0d-485de054fdb6" alt="log in 1" width="500">
</p>

<p align="center">
  <b>Wrong password:</b><br>
  <img src="https://github.com/ahedodeh/EcoTrack/assets/101245228/fb4f93a9-fc9a-4bef-af5a-5761036ce239" alt="log in 2" width="500">
</p>

<p align="center">
  <b>Invalid user name :</b><br>
  <img src="https://github.com/ahedodeh/EcoTrack/assets/101245228/9fb7f49b-4720-4fdb-a3dd-a8889e615c72" alt="log in 3" width="500">
</p>

 **3. Search Users (GET /searchUsers):** The EcoTrack platform offers a robust user search feature, empowering users to find others based on various criteria. Whether users are interested in connecting with individuals who share similar environmental concerns or locating users in specific locations, the search functionality provides a versatile and user-friendly experience.

<p align="center">
  <b>Search without criteria:</b><br>
  <img src="https://github.com/ahedodeh/EcoTrack/assets/101245228/e0da64e3-41f4-4b09-80a2-b0c40e9f0ba9" alt="search 1" width="500">
</p>

<p align="center">
  <b>Search based on location:</b><br>
  <img src="https://github.com/ahedodeh/EcoTrack/assets/101245228/e027baaa-8652-4ebd-bb76-b763cdd4b81b" alt="search 2" width="500">
</p>

 **4. User Profile (GET /profile):** To access user-specific information on EcoTrack, users need to retrieve their profiles using a token-based authentication system.

<p align="center">
  <b>Get user profile:</b><br>
  <img src="https://github.com/ahedodeh/EcoTrack/assets/101245228/3903d45d-079a-4113-8a25-0f7ad06d78a3" alt="get profile" width="500">
</p>

 **5. Update User Profile (PUT /profile):** Authenticated users can send a request with updated information, such as interests, location, or any other customizable profile attributes. The EcoTrack server processes the request, validates the provided data, and updates the user's profile accordingly.

<p align="center">
  <b>Update profile:</b><br>
  <img src="https://github.com/ahedodeh/EcoTrack/assets/101245228/363669ea-5939-48ac-82a5-e376e161cc1d" alt="update profile 1" width="500">
</p>

<p align="center">
  <img src="https://github.com/ahedodeh/EcoTrack/assets/101245228/65d7ecd0-4a98-48e8-a969-c6089170b99c" alt="update profile 2" width="500">
</p>


 **6. Delete User Profile (DELETE /profile):** Authenticated users can initiate this operation by sending a DELETE request to the /profile endpoint. The server processes the request, ensuring the authentication token is present and valid, and then proceeds to delete the user's profile.

<p align="center">
  <b>Delete profile:</b><br>
  <img src="https://github.com/ahedodeh/EcoTrack/assets/101245228/91137ee0-92f0-48b2-9839-5ba241eff1d7" alt="delete profile 1" width="500">
</p>

<p align="center">
  <img src="https://github.com/ahedodeh/EcoTrack/assets/101245228/4a2f6f1b-d563-44ec-a26b-3e3ec9d58c98" alt="delete profile 2" width="500">
</p>
