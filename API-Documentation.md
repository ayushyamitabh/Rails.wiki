### Postman Team:  
API's have been tested locally with the online database in Postman - [view our Postman collection](https://rails-students.postman.co/collections/5786504-975fa2f8-805b-4d3b-91af-eb28ee295465?workspace=2cecddf5-578c-4351-8865-62d25489a70d)

## Table of Contents: 
1. [Response Codes](#response-codes)
2. [General Notes](#general-notes)
3. [Client Side Notes](#how-to-handle-response-on-client-side)
4. [Sign Up](#sign-up)
5. [Get Classes](#get-classes)
6. [Join Class](#join-class)
7. [Create Class](#create-class)
8. [Request Class](#request-class-permission)
9. [Approve Class](#approve-class-permission)
10. [Get User Profile](#get-user-profile)
11. [Create Event](#create-event)
12. [Edit Event](#edit-event)
13. [Get Event Detail](#get-event-details)
14. [Edit Class](#edit-class)
15. [Get Class Details](#get-class-details)
16. [Add Message](#add-message)
17. [Drop Class](#drop-class)

### Response Codes

Response codes follow [HTTP response status codes as specified by Mozilla](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status)

1. `200`  -- Success

2. `202` -- Success, no data was changed

3.  `400` -- Request data was missing something, or ill-formatted

4. `401` -- User could not be authorized (relates to sending and decoding `idToken`)

5. `403` -- User is _student_ when expected type is _teacher_

6. `404` -- Data not found - can be class, or user data, etc from database

7. `406` -- Found error in case like:
```js
.then((someData) => {
		// everything went ok
})
.catch((err) => {
	// found error, will return object like:
		err.whereInApi = 'HandlerName/functionName';
		let returnData = {
			message: 'Something went wrong',
			error: err
		};
})
```  

8. `409` -- Data manipulation failed or process failed half way through, for example: in _signup API_, if fetching user fails after having created user

### General Notes

1. All responses from the API will have a `message` value - this should be shown as the notification if needed
2. All data should be sent in the body of the request
3. All request should use the POST method

### How to handle response on client side

```jsx
fetch(<API_URL>, {
      method: 'POST',
      headers: {
        Accept: 'application/json',
        'Content-Type': 'application/json',
      },
      body: <REQUEST_DATA>,
    })
.then((res) => {
    if (res.status === 200) {
       // success case
    } else {
        // check for other codes if needed,
        // can otherwise just show the message
        message.info(res.message); // import { message } from 'antd';
    }
})
.catch((err) => {
    // Error sending request. Client side should handle
});
```

---

### Sign Up

Use to signup a new user

**API:** https://us-central1-rails-students.cloudfunctions.net/signup  
**Expected Request:**

```json
{
  "email": "test@email.com",
  "name": "Full Test Name",
  "password": "password",
  "type": "student"
}
```
---

### Get Classes

Use to get classes for a certain university

**API:** https://us-central1-rails-students.cloudfunctions.net/getclasses  
**Expected Request:**

```json
{
  "universityName": "CUNY City College",
  "userEmail": "user@email.com"
}
```

**Expected Response:**

Data will contain `approvedEmails` list - use this to check whether the request permission class should be shown. The `key` for each class is also the `classUid`.

```json
{
    "message": "Classes found.",
    "classList": {
        "-LQ_3KhLHrb54nT_MvMB": {
            "approvedEmails": [
                "1@email.com",
                "2@email.com",
                "student@email.com"
            ],
            "description": "Topics in Software Engineering",
            "instructorName": "Full Test Name",
            "meetingTimes": {
                "from": "10:00",
                "to": "13:00"
            },
            "name": "CSC 59939 (L)"
        }
    }
}
```

---

### Join Class

Use this to join a class if the user is pre-approved. Backend also checks for approved status.

**API:** https://us-central1-rails-students.cloudfunctions.net/joinclass  
**Expected Request:**

```json
{
    "universityName": "CUNY City College",
    "classUid": "-LQ_3KhLHrb54nT_MvMB",
	"studentData": {
    	"email": "student@email.com",
    	"uid": "b74c0Ed7sSbLf552CrsGW80t18e2"
	}
}
```

---

### Create Class

Use this to create new class. Backend checks to make sure user is a teacher.

**API:** https://us-central1-rails-students.cloudfunctions.net/createclass  
**Expected Request:**

The `uid` should be the user's UID, this is to make sure the user has proper priviledges. All `classData` is used for the university data as is - adding extra fields will be reflected in the database. `approvedEmails` is not a required field.

```json
{
  "uid": "XCRZgzLysNOaI9pN8neyU5AQxiT2",
  "universityName": "CUNY City College",
  "classData": {
    "name": "CSC 59939 (L)",
    "description": "Topics in Software Engineering",
    "instructorUid": "XCRZgzLysNOaI9pN8neyU5AQxiT2",
    "instructorName": "Full Test Name",
    "approvedEmails": ["1@email.com", "2@email.com"],
    "meetingTimes": {
      "from": "18:30",
      "to": "21:00"
    },
    "meetingDays" : {
        "Monday": "false",
        "Tuesday": "false",
        "Wednesday": "true",
        "Thursday": "false",
        "Friday": "false",
        "Saturday": "false",
        "Sunday": "false"
    }
  }
}
```  

---

### Request Class Permission

Use this as a student to request permission for a class if not preapproved.

**API:** https://us-central1-rails-students.cloudfunctions.net/requestclass  
**Expected Request:**

```json
{
    "universityName": "CUNY City College",
    "classUid": "-LQ_3KhLHrb54nT_MvMB",
    "studentEmail": "student@email.com"
}
```

---

### Approve Class Permission

Use this as an instructor to approve permission for a student.

**API:** https://us-central1-rails-students.cloudfunctions.net/approveclass  

**Expected Request:**  

The `uid` field should be the instructor's UID.

```json
{
  "universityName": "CUNY City College",
  "classUid": "-LQ_3KhLHrb54nT_MvMB",
  "studentEmail": "student@email.com",
  "uid": "XCRZgzLysNOaI9pN8neyU5AQxiT2"
}
```
---

### Get User Profile

Use this to get the overview data for a user when the user is logged in.

**API:** https://us-central1-rails-students.cloudfunctions.net/getprofile

**Expected Request:** 
```
{
  "uid": "users=uid=alkdfja",
  "idToken": "lakfsjlkafjsdlakfjsd" -- https://firebase.google.com/docs/auth/admin/verify-id-tokens#retrieve_id_tokens_on_clients
}
```

**Expected Response:**
```
    {
        "message" : "User profile found",
        "userData" : {
            "displayName": "Full Name",
            "email": "fullname@email.com",
            "type": "student", -- student or teacher
            "universities": {
                "CUNY City College" : {
                    "classUid1" : {
                        "name": "CSC 59939 (L)",
                        "description" : "Topics In Software Engineering",
                        "instructorName" : "Teacher Name",
                        "meetingTimes" : {
                            "from": "18:30",
                            "to": "21:00"
                        },
                        "meetingDays" : {
                            "Monday": false,
                            "Tuesday": false,
                            "Wednesday": true,
                            "Thursday": false,
                            "Friday": false,
                            "Saturday": false,
                            "Sunday": false,
                        },
                        "events" : {
                            "eventUid" : {
                                "postedDate" : "2018-11-06T23:37:04.888Z",
                                "dueDate" : "2018-12-06T23:37:04.888Z",
                                "title" : "First Release",
                                "description" : "asdfkaljsdfas",
                                "priority" : 2,  -- 0 = low, 1 = normal, 2 = high
                            }
                        }
                    }
                }
            }
        }
    }
```
----  
### Create Event  
**API:** https://us-central1-rails-students.cloudfunctions.net/createevent  
**Expected Request:**  
```json
{
	"university": "CUNY City College",
	"classUid": "-LRsKoLsK3AAh8ixYSQm",
	"uid": "JhaI6ZCZpBO1DwnEZFfwDvCqdvl2",
	"eventData" : {
		"allowDiscussion" : "false",
		"allowSubmission": "false",
		"description": "Testin Create Event",
		"dueDate": "2018-12-06T23:37:04.888Z",
		"postedDate": "2018-12-06T23:37:04.888Z",
		"priority": 1,
		"title": "Just testingggggg",
                "hasFile" : "false",
	}
}
```  
----  
### Edit Event  
**API:** https://us-central1-rails-students.cloudfunctions.net/editevent  
**Expected Request:**  
```json
{
	"eventUid": "-LSfaf5N7jm0D1Qvg1aV",
	"classUid": "-LRsKoLsK3AAh8ixYSQm",
	"uid": "JhaI6ZCZpBO1DwnEZFfwDvCqdvl2",
	"eventData": {
            "allowDiscussion" : "false",
            "allowSubmission" : "false",
            "description" : "Testin Create Event",
            "dueDate" : "2018-12-06T23:37:04.888Z",
            "postedDate" : "2018-12-06T23:37:04.888Z",
            "priority" : 1,
            "title" : "TESTING CHANGE",
            "hasFile" : "false", // will have "fileUrl" property if true
	}
}
```  
----  
### Get Event Details
**API:** https://us-central1-rails-students.cloudfunctions.net/geteventdetails  
**Expected Request:**  
```json
{
	"uid": "JhaI6ZCZpBO1DwnEZFfwDvCqdvl2",
	"eventUid": "eventUID1",
	"classUid": "-LRsKoLsK3AAh8ixYSQm"
}
```
----
### Edit Class
**API:** https://us-central1-rails-students.cloudfunctions.net/editclass  
**Expected Request:**
```json
{
	"university": "CUNY City College",
	"classUid": "-LRsKoLsK3AAh8ixYSQm",
	"uid": "JhaI6ZCZpBO1DwnEZFfwDvCqdvl2",
	"classData": {
		"approvedEmails" : ["student@email.com"],
		"description": "Topics in Software Engineering",
		"meetingDays": {
			"Friday": "true",
			"Monday": "false",
			"Saturday": "false",
			"Thursday": "false",
			"Tuesday": "false",
			"Wednesday": "true"
		},
		"meetingTimes": {
			"from": "18:30",
			"to": "21:00"
		},
		"name": "CSC 59939",
		"pendingEmails": ["bob@bobs.com"]
	}
}
```
----
### Get Class Details
**API:** https://us-central1-rails-students.cloudfunctions.net/getclassdetails    
**Expected Request:**
```json
{
	"university": "CUNY City College",
	"classUid": "-LSW4JxPDBTsfzF5xf_D",
	"uid": "1kgD5qD6GLXCbvY4aGvqckQEJe02"
}
```
----
### Add Message
**API:** https://us-central1-rails-students.cloudfunctions.net/addmessage   
**Expected Request:**
```json
{
	"university": "CUNY City College",
	"classUid": "-LRsKoLsK3AAh8ixYSQm",
	"eventUid": "-LSfaf5N7jm0D1Qvg1aV",
	"uid": "1kgD5qD6GLXCbvY4aGvqckQEJe02",
	"name": "Student Name",
	"email": "student@email.com",
	"message": "second one here"
}
```
----
### Drop Class
**API:** https://us-central1-rails-students.cloudfunctions.net/dropclass  
**Expected Request:**
```json
{
	"uid": "1kgD5qD6GLXCbvY4aGvqckQEJe02",
	"university": "CUNY City College",
	"classUid": "-LRsL_mQGzS51wzSPhHH",
	"type": "requested", // 'approved' or 'requested'
	"email": "student@email.com"
}
```
