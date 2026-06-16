My Look - Salon Booking Application

Project Overview
  My Look is a salon booking application developed using Flutter and Firebase. The application allows customers to explore salon services, book appointments, manage their profiles, make payments, and track booking history. It also provides an admin panel for managing services and monitoring customer bookings.
  The goal of this project is to simplify the appointment booking process, improve customer experience, and provide efficient booking management for salon businesses.
__________________________________________________________________________________________
Technology Stack
    Frontend
      •	Flutter
      •	Dart
      •	Material Design
    Backend
      •	Firebase Authentication
      •	Firebase Realtime Database
    Third-Party Services
      •	Cloudinary (Image Storage)
__________________________________________________________________________________________
User Features
    Authentication
      •	User Registration
      •	User Login
      •	Logout
    Service Management
      •	View all salon services
      •	Search available services
      •	View service details including image, description, duration, and price
    Appointment Booking
      •	Select appointment date
      •	Choose available time slot
      •	Select payment method
      •	Confirm booking
    Payment Integration
      •	Cash Payment
      •	Online Payment 
    Booking Management
      •	View booking history
      •	Cancel appointments
      •	Submit cancellation reason
    Profile Management
      •	View profile information
      •	Update personal details
      •	Change profile image
________________________________________
Admin Features
    Dashboard
      •	Total Users
      •	Total Services
      •	Total Bookings
      •	Today's Appointments
    Service Management
      •	Add New Services
      •	Update Service Details
      •	Delete Services
      •	Upload Service Images via Cloudinary
    Booking Management
      •	View All Bookings
      •	Confirm Appointments
      •	Mark Appointments as Completed
      •	Cancel Appointments
    Booking Status
      •	Pending
      •	Confirmed
      •	Completed
      •	Cancelled
________________________________________
Database Structure
    Users
      Stores customer information:
        •	User ID
        •	Name
        •	Email
        •	Mobile Number
        •	Profile Image
    Services
      Stores salon service information:
        •	Service ID
        •	Service Name
        •	Description
        •	Price
        •	Duration
        •	Image URL 
    Bookings
      Stores appointment information:
        •	Booking ID
        •	User ID
        •	Service ID
        •	Appointment Date
        •	Time Slot
        •	Payment Method
        •	Payment Status
        •	Booking Status
    •	Cancellation Reason
    
