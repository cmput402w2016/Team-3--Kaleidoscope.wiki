## User Stories

1. As a User, I want to be able to stream a video to certain people.
2. As a User, I should receive a notification if an event is happening nearby (have a radius).
3. As a User, I want to be able to define the radius of interest.
4. As a User, I want to be able to report a traffic incident.
5. As a User, I want to join a streaming session in my area of interest.
6. As an Developer, I want to store a streaming session from users in HDFS.

## Use Cases

### Use Case 1

* Actors: User
* Goal: Stream a video for others to join and watch
* Trigger: User touches button in center of screen of the app to start the stream
* Precondition: User has opened the application and wants to stream an event
* Postcondition: Stream is sent to server.

### Use Case 2

* Actors: User
* Goal: Receive a notification when there is an even happenening within the User's radius
* Trigger: Event happens within User's location radius
* Precondition: User has app installed and an account.
* Postcondition: Notification pops up on app screen asking to join stream.

### Use Case 3

* Actors: User
* Goal: Define the location radius for viewing events
* Trigger: User touches settings button and changes the radius via dropdown list
* Precondition: User is on home screen and selects the settings button
* Postcondition: Changes the location radius for User

### Use Case 4a

* Actors: User
* Goal: Add an event/description of the stream
* Trigger: User touches the Report Incident button after the User's stream has started
* Precondition: User has started a stream and touched the Report Incident button in the app
* Postcondition: Dialog box appears where the User can choose a severity level for the traffic incident

### Use Case 4b

* Actors: User
* Goal: Add an event/description without a stream
* Trigger: User touches the Report Incident button in the app
* Precondition: User touched the Report Incident button of the app to send an incident event
* Postcondition: Dialog box appears where the User can choose a severity level for the traffic incident

### Use Case 5

* Actors: User
* Goal: Join stream in your local area radius
* Trigger: User selects a local stream that is currently streaming to join
* Precondition: User has app installed and is on the home screen
* Postcondition: Requests the stream from server and joins the stream

### Use Case 6

* Actors: Developer, User
* Goal: Store the stream from User's on HDFS
* Trigger: User has finished a stream
* Precondition: User is at an event and has finished streaming.
* Postcondition: Stream is sent to HDFS for storage