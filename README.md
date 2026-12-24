Transport Management System (JavaFX)

A desktop app for managing university transport — students, buses, vans, bus passes, and payments. Built in Java with JavaFX as a two-person object-oriented programming semester project at COMSATS University Islamabad.

Features
Student registration — create students with hostelite / non-hostelite types
Fleet management — add buses and vans, track total and available seats
Smart pricing — automatic discount for hostelite students, applied per vehicle
Bus pass generation — issue passes linking a student to a vehicle and route
Two payment methods — online payment (transaction ID) and bank challan (challan number with expiry date)
Data persistence — students, vehicles, and routes are saved to and loaded from files, so data survives restarts
OOP concepts used
Inheritance — Vehicle is the base class for Bus and Van
Abstract classes & polymorphism — abstract Payment with printDetails() implemented by OnlinePayment and BankChallan
Encapsulation — private fields with constructors and getters throughout
Enums — StudentType (hostelite / non-hostelite) drives the discount logic
Collections — ArrayList for passengers, vehicles, and routes
File I/O — CSV-style save/load using buffered readers and writers with try-with-resources
Tech stack
Java 21
JavaFX (FXML views with controllers — 9 screens)
Maven (with wrapper, no separate install needed)
How to run

Requires JDK 21 or newer. Maven downloads JavaFX and all other dependencies automatically.

bash
# Linux / macOS
./mvnw clean javafx:run

# Windows
mvnw.cmd clean javafx:run
Data files

students_written.txt, transports_written.txt, and routes_written.txt are the app's file-based data store — they are written and read by the app at runtime.
