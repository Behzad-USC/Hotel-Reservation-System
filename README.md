## Overview
This project is centered around managing hotel reservations using Python classes and methods. <br>
It defines classes representing persons, hotels, and reservations with inheritance, encapsulation, and method overriding concepts in mind.

## Academic Context
This project was completed as part of DSCI 510 – Principles of Programming for Data Science at the University of Southern California. The assignment specification and starter code were provided by the course instructor. All implementation and logic are my own.

## Files
Hotel-Reservation-System.ipynb: Contains implementations of all required functions

## Implementations
1. Class Person <br>
The Person class represents an individual who may make hotel reservations. This class is essential to handle personal information related to reservations.

2. Class Reservation <br>
The Reservation class represents a booking at the hotel. This is a base class and will be extended by RegularReservation and VIPReservation classes for different room types.

3. Class RegularReservation <br>
The RegularReservation class inherits from the Reservation class and represents a booking for a standard room.

4. Class VIPReservation <br>
The VIPReservation class also inherits from Reservation but represents a booking for a more expensive, fancier room.

5. Class Hotel <br>
The Hotel class handles hotel-related information and reservations. <br>
This class interacts with the Person and Reservation classes to manage bookings.