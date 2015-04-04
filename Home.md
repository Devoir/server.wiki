#Devoir API

***

#Users
**GET /api/users**   
Parameters: NONE  
Returns a list of all users. For use by admin only.   

**POST /api/users**   
Parameters: username, email   
Creates a new user   

**GET /api/users/{userID}**   
Parameters: userID, token   
Returns the specified user   

**PUT /api/users/{userID}**   
Parameters: userID, token, username, password, email   
Updates the specified user   

**GET /auth/google**   
Parameters: none    
The request will be redirected to Google for authentication   

**POST /api/login**   
Request Body:

    {
        email: 'example@email.com'
    }

Response Body:

    {
        id: 1,
        email: 'example@email.com',
        display_name: 'John Doe'
    }

Logs in the user.   

**POST /api/logout**   
Logs out the user   

#Courses
**GET /api/users/{userID}/courses**   
Response Body:

    [{
        id: 7,
        name: 'CS 428',
        color: '#FF0000',
        visible: true,
        ical_feed_url: 'Some URL',
        user_id: 5
    },
    {
        id: 8,
        name: 'CS 450',
        color: '#FF0000',
        visible: false,
        ical_feed_url: 'Some URL',
        user_id: 5
    }]

Returns a list of the user's calendars.

**GET /api/courses**   
Request Body:

    {
        user_id: 5
    }

Response Body:

    [{
        id: 7,
        name: 'CS 428',
        color: '#FF0000',
        visible: true,
        ical_feed_url: 'Some URL',
        user_id: 5
    },
    {
        id: 8,
        name: 'CS 450',
        color: '#FF0000',
        visible: false,
        ical_feed_url: 'Some URL',
        user_id: 5
    }]

Returns a list of the user's calendars.

**POST /api/courses**   
Request Body:

    {
        name: 'CS 428',
        color: '#FF0000',
        visible: true,
        ical_feed_url: 'Some URL',
        user_id: 5
    }

Response Body:

    {
        id: 15
    }

Imports the course if there is an icalFeedURL. Otherwise, creates a course from the information provided. Returns the ID of the created course.    

**GET /api/courses/{courseID}**   
Request Body:

    {
        user_id: 5
    }

Response Body:

    {
        id: 7,
        name: 'CS 428',
        color: '#FF0000',
        visible: true,
        ical_feed_url: 'Some URL',
        user_id: 5
    }

Returns the specified calendar.   

**PUT /api/courses/{courseID}**   
Request Body:

    {
        name: 'CS 428',
        color: '#FF0000',
        visible: true,
        ical_feed_url: 'Some URL',
        user_id: 5
    }

Response Body:

    {}

Updates the specified calendar.   

**DELETE /api/courses/{courseID}**   
Request Body:

    {
        user_id: 5
    }

Response Body:

    {} 

Deletes the specified calendar.   

#Tasks
**GET /api/courses/{courseID}/tasks**   
Parameters: userID   
Returns all the tasks for a particular calendar.   

**POST /api/courses/{courseID}/tasks**   
Request Body:
Note on Dates: Use ISO format https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/toISOString

    {
        name: 'homework1',
        description: 'boring stuff',
        start_date: '2011-10-05T14:48:00.000Z',
        end_date: '2011-10-05T14:48:00.000Z',
        complete: false,
        visible: false,
        user_last_updated: '2011-10-05T14:48:00.000Z',
        ical_last_updated: '2011-10-05T14:48:00.000Z',
        course_id: 10
    }

Response Body:

    {
        id: 25
    }

Creates a new task belonging to the specified calendar.   

**POST /api/courses/{courseID}/tasks/import**   
Request Body:

    {
        icalFeed: 'some url'
    }

Response Body:

    [{
         id: 10,
         name: 'homework1',
         description: 'boring stuff',
         start_date: '2011-10-05T14:48:00.000Z',
         end_date: '2011-10-05T14:48:00.000Z',
         complete: false,
         visible: false,
         user_last_updated: '2011-10-05T14:48:00.000Z',
         ical_last_updated: '2011-10-05T14:48:00.000Z',
         course_id: 10
      },
      {
         id: 11,
         name: 'homework2',
         description: 'boring stuff',
         start_date: '2011-10-05T14:48:00.000Z',
         end_date: '2011-10-05T14:48:00.000Z',
         complete: false,
         visible: false,
         user_last_updated: '2011-10-05T14:48:00.000Z',
         ical_last_updated: '2011-10-05T14:48:00.000Z',
         course_id: 10
      }]

Parameters: icalFeed  
Imports events from icalendar into course

**GET /api/tasks/{taskID}**   
Request Body:

    {
        user_id: 5
    }

Response Body:

    {
        id: 10,
        name: 'homework1',
        description: 'boring stuff',
        start_date: '2011-10-05T14:48:00.000Z',
        end_date: '2011-10-05T14:48:00.000Z',
        complete: false,
        visible: false,
        user_last_updated: '2011-10-05T14:48:00.000Z',
        ical_last_updated: '2011-10-05T14:48:00.000Z',
        course_id: 10
    }

Gets the specified task.   

**PUT /api/tasks/{taskID}**   
Request Body:

    {
        name: 'homework1',
        description: 'boring stuff',
        start_date: '2011-10-05T14:48:00.000Z',
        end_date: '2011-10-05T14:48:00.000Z',
        complete: false,
        visible: false,
        user_last_updated: '2011-10-05T14:48:00.000Z',
        ical_last_updated: '2011-10-05T14:48:00.000Z',
        course_id: 10
    }

Response Body:

    {}

Updates the specified task.

**DELETE /api/tasks/{taskID}**   
Request Body:

    {
        user_id: 5
    }

Response Body:

    {}

Deletes the specified task.