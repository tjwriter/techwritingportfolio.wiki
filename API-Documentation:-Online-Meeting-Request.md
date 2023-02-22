# CreateMeeting  

Creates an online meeting.

## Request Syntax

```
POST https://sampledoc/meetingsURL/
Content-type: application/json

{
   "MeetingHostName": "string",
   "MeetingTime": "string", 
   "MeetingDuration": "integer",
"Attendees": [ 
      { 
         "AttendeeName": "string",
         "AttendeeEmail": "string"
      }
   ]
}
```

## Request Elements

The request should include the following data in JSON format.

| Parameter | Description | Type | Required | Notes |
--- | --- | --- | --- | ---
| MeetingHostName | Name of the person hosting the meeting | String | Yes | |
| MeetingTime | Time the meeting will begin | String | Yes | Timezone: GMT. Format:  YYYY-MM-DD HH:MM:SS |
| MeetingDuration | Length of the meeting in minutes | integer | Yes | |
| Attendees | Who is invited to the meeting | Array of attendee objects | No | |
| Attendee: AttendeeName | Name of attendee | String | No | |
| Attendee: AttendeeEmail | Email address of attendee | String | No | Attendee will automatically be invited to the meeting via the provided email address |


## Response Syntax

```
HTTP/1.1 201
Content-type: application/json

{
   "Meeting": { 
      "MeetingId": "integer",
      "JoinURL": "string",
   }
}
```

## Response Elements

If the action is successful, the service sends back an HTTP 201 response.

The response includes the following data in JSON format.

| Parameter | Description | Type | Notes |
--- | --- | --- | ---
| Meeting | Meeting information, including the ID and join URL | Meeting object | |
| Meeting: MeetingID | Unique numerical identifier for the meeting | String | Expires 30 days after the meeting ends | 
| Meeting: JoinURL | Web link to join the online meeting | String | Expires as soon as the meeting is closed by the host | 


## Errors

| Error Code | Error String | Description |
--- | --- | --- 
| 400 | BadMeetingRequest | The input parameters did not match the server requirements |
| 410 | ForbiddenClient | The client sending the request is not permitted to create online meetings |
| 423 | ServiceUnavailable | The online meeting creation service is currently unavailable |
| 500 | RequestRateExceeded | The client exceeded its request rate limit. Too many requests sent within too short a time frame. |


