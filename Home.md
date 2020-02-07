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