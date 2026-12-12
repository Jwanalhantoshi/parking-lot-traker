# parking-lot-traker
# Parking Lot Tracker

Parking Lot Tracker is a web-based parking reservation system built with **Flask** and **MySQL**. Users can check parking availability, reserve a spot for a selected vehicle and time period, and cancel an existing reservation. The dashboard shows the total number of parking spots and how many are available or reserved.

## Features

- View parking spots and their current availability.
- Create a reservation by selecting a vehicle, a parking spot, and a start and end time.
- Cancel a reservation and see the updated parking status on the dashboard.
- Find vehicle records by license plate using an indexed lookup.

## How Reservations Work

When a user creates a reservation, the Flask application inserts the record into MySQL. An `AFTER INSERT` trigger updates the parking spot's availability. When the user cancels a reservation, an `AFTER DELETE` trigger checks whether any reservations remain for that spot before marking it available. The application uses `COMMIT` to save successful changes and `ROLLBACK` when an operation fails.

## Database Design

The `parking_lot_tracker` database is organized around four related tables.

| Table | Purpose |
| --- | --- |
| `user` | Stores user records. |
| `cars` | Stores vehicle records, including license plates. |
| `parkings` | Stores parking spots and their availability status. |
| `reservations` | Links users, vehicles, and parking spots to reservation time periods. |

The project includes an Enhanced Entity–Relationship Diagram (EERD) and a relational schema that shows how the tables connect through primary and foreign keys.

## SQL Implementation

- **Foreign keys and cascading actions** maintain relationships between reservations and their linked records.
- **Triggers** update parking availability when reservations are created or removed, including when related user or vehicle records are deleted.
- **Transactions** commit successful reservation changes and roll back failed operations.
- **Indexes** support license plate lookups and queries on reservation times.
- **Views and joins** provide access to related data and help verify reservation details.
- **A check constraint** ensures that a reservation starts before it ends.

## Tech Stack

| Layer | Technology |
| --- | --- |
| Database | MySQL |
| Backend | Python and Flask |
| Database connection | MySQL Connector/Python |
| Frontend | HTML and CSS |

## Project Credits

Developed for the **Database Management Systems** course at **Shaqra University** by **Danah Abdullah, Htwn Alangry, Jwan Bjad, Salma Atipa, and Doha Ahmed**, under the supervision of **Dr. Turkea Aljuaid**.
