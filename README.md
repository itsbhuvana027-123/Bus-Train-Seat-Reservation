# Bus / Train Seat Reservation & Cancellation System

**C Language Mini Project**

**University Registration Number:** `26011CSEAI0020`

## 1. Project Overview

The Bus / Train Seat Reservation & Cancellation System is a console-based application developed using the C programming language. It helps manage seat bookings, cancellations, passenger details, and seat availability.

## 2. Objectives

- To manage seat reservations efficiently.
- To store passenger details using structures.
- To check seat availability.
- To provide booking and cancellation options.
- To display seat occupancy information.

## 3. Features

- Initializes 40 seats as available.
- Allows booking a selected seat.
- Automatically assigns the first available seat.
- Prevents duplicate seat bookings.
- Allows cancellation of existing reservations.
- Searches for passengers by name.
- Displays booked and available seats.
- Calculates total bookings, available seats, and occupancy percentage.
- Validates seat numbers and passenger details.

## 4. Technologies Used

- **Programming Language:** C
- **Compiler:** GCC
- **Concepts:** Structures, Arrays, Functions, Loops, Conditional Statements, and String Handling.

## 5. Data Structure

The program uses a structure named `Seat` containing:

- `seatNo` - Seat number
- `passengerName` - Passenger name
- `age` - Passenger age
- `isBooked` - Booking status (`1` = Booked, `0` = Available)

An array of 40 structures is used to manage the seats.

## 6. How to Compile and Run

Using GCC:

```bash
gcc -std=c11 -Wall -Wextra -pedantic 26011CSEAI0020_Bus_Train_Reservation.c -o reservation
```

Run the program:

```bash
./reservation
```

On Windows:

```bash
reservation.exe
```

## 7. Limitations

The booking details are stored in memory and are reset when the program exits. Permanent storage can be added as a future enhancement.

## 8. Conclusion

This project demonstrates the practical application of C programming concepts in a simple reservation management system. It provides a basic understanding of booking operations, data management, and seat availability tracking.

## Project Files

- `26011CSEAI0020_Bus_Train_Reservation.c` - C source code
- `26011CSEAI0020_Bus_Train_Reservation_Project_Report.docx` - Project report
- `26011CSEAI0020_Sample_Run_Output.txt` - Sample program output
