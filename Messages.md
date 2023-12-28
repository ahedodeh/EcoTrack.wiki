
## Messaging Between Users:

### In order to facilitate communication and exchange of information, EcoTrack requires users to log in before engaging in any messaging activities. This ensures that messages are associated with authenticated user accounts. 

  ** Send message (POST /messages):** When sending a message, users are required to provide the recipient's username along with the message content. Before processing the message, EcoTrack performs a check to ensure the validity of the recipient's username, confirming that the intended recipient exists within the platform.


<p align="center">
  <b>Send a message:</b><br>
  <img src="https://github.com/ahedodeh/EcoTrack/assets/101245228/bed990d0-7db7-4ba3-8434-1fc75ec5e672" alt="mssg 1" width="500">
</p>

<p align="center">
  <b>If the user name not exists:</b><br>
  <img src="https://github.com/ahedodeh/EcoTrack/assets/101245228/06449795-55d9-4fa6-8fc7-46fff1f0eae6" alt="mssg 2" width="500">
</p>

 ** Get the messages (GET /messages):** This endpoint allows users to access details about all messages associated with their account, providing a comprehensive view of their communication history. 


<p align="center">
  <b>Valid log in:</b><br>
  <img src="https://github.com/ahedodeh/EcoTrack/assets/101245228/bed990d0-7db7-4ba3-8434-1fc75ec5e672" alt="mssg 3" width="500">
</p>
