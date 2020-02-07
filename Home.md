Welcome to the open-lab-scheduler wiki!

Here's a quick run down of the app.

# RoomAvailability table.

Has time slots in it that rooms are available for tutors to schedule their open lab hours.

id, quarter, room, start time, end time

# Tutor Table

These the tutors.

id, first name, last name, email

# Course Offering Table

id, course, quarter, instructor

e.g. CMPSC 8, W20, Mirza

# Tutor Assignment Table

Assigns a tutor to a course offering.

id, course_offering_id, tutor_id

# TimeSlotAssignment table

Each row in this table represents a tutor that is assigned to some start time and end time for some course offering in some room availability.  The time slot should be properly within the room availability (ie. the start time should not be before the start time of the availability and the end time should not be after the end time of the availability.)

These rows all expected to have a fixed duration, e.g. 30 minutes, that is set as a global constant in the application.  Note however, that we still store both the start and end time, as the value of that global constant might change from quarter to quarter.


id, tutor id, room availability id, course offering id, start time, end time

* we get the tutor name through the tutor id
* we get the room name through the room availability id
* we get the course name and quarter through the course offering id
* we can check that the start time and end time are legal by comparing with the start/end time of the room availability id

# How is the TimeSlotAssignment populated

The suggestion is that when a tutor logs in, and selects a course offering to which they are assignd, they can be directed to a page where they can sign up (or remove themselves) from open lab hour time slots. 

They will see a page that might be super long, but will be very simple.

It will list all of the availability in all of the room availabilities for the quarter in which the course offering is scheduled, but those will be broken into slots of, say 30 minutes in duration.
(The 30 minutes is a value that might be defined in an application.property).

```
app.timeslotlength: 30
```

They will see each of those slots (each of which corresponds to a potential row that could be added to the TimeSlotAssignment table) with a button that allows them to select or unselect the time slot.  Selecting will use AJAX similar to that in mapache-search, and it will add a row to the TimeSlotAssignment table.   Unselecting deletes that row from the TimeSlotAssignment table.

What the user sees is: 

Room, Day, Start time, end time

The row in the database table will also have tutor id, and course offering id, but those will be fixed for the entire page since the tutor will have logged in, and will have selected a particular course offering before navigating to this page.    The Room and Day will be represented by a particular RoomAvailability id.   

# What info is displayed to the public?

Based on the information in the TimeSlotAssignment table, we allow public users to select a quarter, and a course, and then they see a list of all TimeSlotAssignments, sorted by day of week, time of day, and room.  The exact format of that is TBD, but basically, it would be a schedule, showing for each time slot in which there are tutors available, which tutors are available, and in which rooms.

e.g. 

```
Monday  8:00am-9:30am    CSIL          Chris Gaucho, Liz del Playa, Jose Sabado
Tuesday 5:00pm-5:30pm    Phelps 3525   Chris Gaucho
Tuesday 5:30pm-6:00pm    Phelps 3525   Chris Gaucho, Ryan Yang
Tuesday 6:00pm-6:30pm    Phelps 3525   Ryan Yang, Susan Cheadle
Tuesday 6:00pm-6:30pm    CSIL          Jose Sabado
etc.
```

The UI/UX could certainly be improved, but this is the basic idea.   If there is a better way to
display the information, great!!!   But this is MVP.