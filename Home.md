# Team Jess-ters  tasks

# Views and routes## 
* Entry page – login or new user register
* Admin views - planes
* persistent navigation – new plane button or new flight
  - second level
* new plane form  - CREATE/SET   - /airplanes
* display of plane rows etc once new plane has been submitted  -GET  -airplanes/id
* Admin views – flights - /flights
* new flight form - /flights  - SAVE to DB
* display of all flights once new flight has been submitted –GET  /flights/index
* User views
**search for flight – form + a SEARCH FLIGHTS FUNCTION  - GET
*search flight results – list of flights matching criteria – GET  - /flights???
* view flight – shows  details of specific flight  - /flight/3
* view flight seat details – shows seat configuration PLUS which seats are available  - SEAT AVAILABILITY FUNCTION. Change visual appearance of seat once it has been clicked  /flight/3/seat????
* o	confirm details and book – form + SET/SAVE
## Models
* Airplane
* Flight
* User
* Reservation
* Validations and conflict management
**Server side reservation conflicts, and client/server race conditions involving reservations, can be avoided by having a validator in app/models/reservation.rb.

Seed data## 
Add seed data
Functions and actions

Functions## 
SEAT FUNCTIONS###  

1. SEAT NAME
How do I tell if a seat is available or not?  Do I need to have something in the DB model for available?
row= [1,2,3,4]
column = [A,B,C,D,E,F, G]
need to loop through rows and columns and create a new array that concatenates each row and column
seat = row number + row name
seat = [A1,A2,A3,A4, B1,B2,B3,B4]


1. NUMBER OF SEATS (FOR FLIGHT CREATION)
function – how many seats in total = number of rows * number of columns

1. IS SEAT AVAILABLE FUNCTION??
on click add:
seat to a new array – seat taken array? OR have an id on a seat like tic tac toe?  CHANGE COLOUR OF SEAT WHAT APPROACH



###SEARCH FUNCTION – FIND THE FLIGHT
inputs will be where flying from (origin) and where flying to (destination) – 
if origin === input AND
destination === input
return flight no

###important on click actions
•	from admin save – save the information to the DB
•	from user search – search DB
•	from users seat selection – save to DB
###User management
password protection
distinguish admin and travelers
Look and feel and layout



