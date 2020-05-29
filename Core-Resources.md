##### Table of Contents
* [Event](#event)

<a name = "event">

## Event
This is an object representing an event that ACM hosts. You can add, modify, delete, and retrieve event objects from the MongoDB database.



### The Event Object

Represents one specific event that ACM hosts.
#### Attributes
---
**title**, _string_

Title of the event.

---
**location**, _string_

The location of the event, or in other words, where the event takes place.

---
**startTime**, _date_

The time at which the event starts.

---
**endTime**, _date_

The time at which the event ends.

---
**checkIn**, _string_

The check in code for the event (for membership points on the ACM portal).

---
**tags**, _array of strings_

The list of tags that are associated with the event. Examples of tags are "Social" and "Workshop."

---
**url**, _string_

The URL to the splash page generated for the event.

---
##### 
### Retrieve Event

