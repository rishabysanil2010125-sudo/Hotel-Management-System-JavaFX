# Hotel Management System (JavaFX)

A desktop hotel room and booking management application built individually using **Java 17** and **JavaFX**.

## Features

- Add rooms with a room number, category (Single, Double, Deluxe), and price.
- View all rooms or filter to available rooms.
- Register a customer and book an available room.
- Check out a booked room and restore its availability.
- View room and customer tables in a JavaFX graphical interface.
- Validate duplicate room numbers, positive prices, required customer details, and active bookings on checkout.

## Technology

Java, JavaFX, Maven. **No database is used:** all room and customer records are held in memory and reset when the application closes.

## Run locally

1. Install **JDK 17 or newer** and **Apache Maven**.
2. Open a terminal in this repository.
3. Run:

```bash
mvn clean javafx:run
```

Maven will download JavaFX dependencies on first use. A graphical desktop environment is required.

## Project structure

```text
src/main/java/HotelManagementSystem.java  # JavaFX application
pom.xml                                   # Maven/JavaFX setup
original/HotelManagementSystem_original.java.txt  # Original source backup
```

## Screenshots

Once the application is running, capture the room-management and booking interface and place screenshots in a `screenshots/` folder. Add links to those screenshots here.

## Limitations / future work

- Data is not persisted between launches.
- No authentication, payment processing, or reservation dates.
- Possible extensions: database persistence, room search, and booking history.

## Author

Individual academic / portfolio project.
