[README.md](https://github.com/user-attachments/files/35857561/README.md)
# QueueMate: Barangay Service Queue Management System

A Java desktop application that helps barangay staff organize residents waiting for common barangay services. QueueMate provides a graphical interface for registering residents, assigning queue numbers, calling the next resident, and recording completed transactions.

1. Project Description

Barangay halls provide services such as Barangay Clearance, Certificate of Residency, and Certificate of Indigency. When many residents visit at the same time, manual queue management can cause long waits and confusion about whose turn is next.

QueueMate addresses this by maintaining a digital queue with automatically assigned numbers and clear transaction statuses. Barangay staff can manage the queue through a Java Swing graphical user interface (GUI).

2. Problem Being Addressed

Manual queue management can make it difficult for staff to track residents, identify the next person to be served, and keep transaction records organized. This may lead to confusion, delays, and difficulty monitoring completed services.

3. Project Objectives

- Develop a Java-based GUI application for managing the waiting queue at a barangay hall.
- Automatically assign a unique queue number to each registered resident.
- Record each resident's name and requested service.
- Display the current waiting list and completed transactions.
- Allow staff to call the next resident and update transaction statuses.
- Reduce confusion and make queue management more organized.
- Apply Java programming and Object-Oriented Programming (OOP) concepts.

4. Target Users

- **Barangay staff:** Register residents, manage the queue, call the next resident, and update transaction statuses.
- **Residents:** Receive a queue number and wait for their turn to be served.

5. Main Features

- **Add Resident:** Opens a form for the resident's name and requested service.
- **Automatic Queue Number:** Assigns a sequential queue number to each new resident.
- **Waiting List:** Displays residents whose transactions are waiting or currently being served.
- **Call Next Number:** Calls the next waiting resident and changes their status to `Serving`.
- **Mark as Completed:** Changes the active resident's status to `Completed`.
- **Completed Transactions:** Displays residents whose services have been completed.
- **Dashboard Counters:** Shows total residents, waiting residents, residents currently being served, and completed transactions.
- **Input Validation:** Prevents registration when the resident name field is empty and displays notices for invalid queue actions.
- **Local Record Saving:** Saves queue records to `queuemate_records.txt` and loads them when the application starts.

6. Technologies Used

- **Java** – Main programming language.
- **Java Swing** – Builds the desktop graphical user interface.
- **AWT** – Provides GUI layout, colors, fonts, and related interface elements.
- **Java Collections (`ArrayList`)** – Stores queue tickets while the program is running.
- **Java I/O and NIO** – Reads and writes local queue records.
- **Base64** – Encodes resident names in the local text file representation.

7. Team Members and Roles

| Team Member | Role | Responsibilities |
|---|---|---|
| Jeus P. Gonzales | Project Leader | Coordinates tasks, monitors deadlines, leads the team, and helps with system design. |
| Mark Eric N. Matira | Lead Programmer | Handles Java coding and OOP implementation and helps with system design. |
| Krystal Charmie R. Basbas | Documentation Lead | Prepares the README, testing documents, and screenshots and helps with system design. |

Team Name: SyntaxError  
Team Number: 4  
Section:IT-2112

#8. OOP Concepts Demonstrated

Encapsulation

Classes such as `Resident`, `QueueTicket`, `BarangayService`, and `QueueManager` use private fields. Public getter methods provide controlled access to information, while methods such as `updateStatus()` manage changes to a ticket's status.

Inheritance

`ClearanceService`, `ResidencyService`, and `IndigencyService` extend the parent class `BarangayService`. They inherit its shared service information and methods.

Abstraction

`BarangayService` is an abstract class. It defines shared service information and declares the abstract method `displayServiceDetails()`, which each specific service class implements.

Polymorphism

The application uses a `BarangayService` reference to hold different service objects. When `displayServiceDetails()` is called, the implementation belonging to the actual service object is used. The three service classes override this method.

Other Java Concepts

- Classes and Objects: `Resident`, `QueueTicket`, `QueueManager`, and the service classes represent the application's data and operations.
- Methods: Methods such as `addResident()`, `callNext()`, `displayQueue()`, and `markCompleted()` perform system operations.
- Exception Handling: `try-catch` blocks handle file errors and queue-related exceptions.
- ArrayList: Stores queue tickets in memory while the application runs.

 9. Instructions for Running the Program

 Requirements

- A computer with a Java Development Kit (JDK) installed.
- A terminal or command prompt.

Steps

1. Download or clone the project repository.
2. Make sure the source file is named `QueueMate.java` (the public class is named `QueueMate`).
3. Open a terminal or command prompt in the folder containing `QueueMate.java`.
4. Compile the program:

   ```bash
   javac QueueMate.java
   ```

5. Run the application:

   ```bash
   java QueueMate
   ```

6. Use **Add Resident** to register a resident, choose a requested service, and submit the form.
7. Select **Call Next Number** to serve the next resident.
8. Select **Mark as Completed** when the active transaction is finished.

The application creates `queuemate_records.txt` in the working directory to save queue records. Keep this file if you want the saved records to be available the next time you run the program.

10. Sample Screenshots

The screenshots below show the application's dashboard and example queue operations.

Empty Dashboard

<img width="1918" height="1005" alt="01-dashboard-empty" src="https://github.com/user-attachments/assets/eae43c44-4af9-4b08-aaa1-4ac570845026" />

Waiting List

<img width="1918" height="1003" alt="02-waiting-list" src="https://github.com/user-attachments/assets/23488ba0-6bb9-42d4-b959-5690fb99e85b" />

Successful Resident Registration

<img width="1918" height="1006" alt="03-registration-success" src="https://github.com/user-attachments/assets/1aea2905-4f4d-42d5-ae65-809396276e6f" />

Calling the Next Resident

<img width="1918" height="1006" alt="04-call-next-resident" src="https://github.com/user-attachments/assets/24e513b2-5365-4634-bec2-1763e5557915" />

UML Class Diagram

The UML class diagram below shows QueueMate's main classes and their relationships. It includes the `QueueMate` interface class, `QueueManager`, `QueueTicket`, `Resident`, the abstract `BarangayService` class, and its three service subclasses: `ClearanceService`, `ResidencyService`, and `IndigencyService`. It also shows the queue-management relationships and the local record file used to save and load queue data.

<img width="1918" height="1006" alt="04-call-next-resident" src="https://github.com/user-attachments/assets/e575d408-f0d2-46ce-9ca1-60d6b84177c1" />

11. Known Limitations

- QueueMate is a desktop application and must be run on a computer with Java installed.
- It does not provide online registration or appointment booking.
- It does not send SMS or email notifications.
- It does not include an online payment system.
- It does not use an online database or cloud storage.
- Queue records are stored locally in a text file, not in a centralized database.
- It is intended for a small barangay office and is not designed as a large-scale government queue system.
- The application is designed for local use and does not provide multi-user synchronization across different computers.

12. Future Improvements

- Add a database to manage resident and transaction records more reliably.
- Add search, filtering, and record-editing options.
- Add printable queue slips and transaction summaries.
- Add user accounts and access levels for staff.
- Add optional SMS or email notifications.
- Develop a networked or web-based version for access from multiple devices.
- Improve reporting and queue statistics.

13. Project Contributors

This project was developed by **SyntaxError – Team 4**, Section **IT-2112**:

- **Jeus P. Gonzales** – Project Leader
- **Mark Eric N. Matira** – Lead Programmer
- **Krystal Charmie R. Basbas** – Documentation Lead

Repository

- **Repository name:** `Queuemate-System`
- **GitHub:** <https://github.com/j-uz/Queuemate-System>

