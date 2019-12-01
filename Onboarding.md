## Onboarding

### Installation
Clone the following repositories... <br>
Interview Service: <br>
`​https://github.com/revaturelabs/Interview-Service.git` <br>
User Service: <br>
`​https://github.com/revaturelabs/Interview-Tracker-Dev-Service.git` <br>
Interview Service (Angular Side): <br>
`https://github.com/revaturelabs/Interview-Tracker-Angular.git` <br>

### Spring Enviroment Variables
`JDBC_URL: jdbc:postgresql://postgresql-class.cks98gmxels6.us-west-1.rds.amazonaws.com:5432/interview_tracker_db`
         `?currentSchema=user_service`
<br>
`JDBC_USERNAME: sep1909` <br>
`JDBC_PASSWORD: interview123`

### Navigation

1. Log in using the following credentials: <br>
`username: admin` <br>
`password: admin`

2. The navigation bar is at the top of the screen with the following options:
* View Profiles <br>
Shows the list of prospects profiles already in the database. <br>
* View Jobs <br>
Shows all the jobs in the database that still have an open position. <br>
* View Interviews <br>
Lists all the interviews in the database. <br>

3. Create. The first element on the navigation bar used to create new entries on the database.
* Job <br>
Creates a new Job Offering
* Profile <br>
Creates a new Interviewee profile with a Name, Last name and Skills.
* Interview <br>
Creates a new Interview date to be linked with an already existing profile.