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

