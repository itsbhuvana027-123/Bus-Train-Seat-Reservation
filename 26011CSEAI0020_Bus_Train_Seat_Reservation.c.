/*
Project: Bus / Train Seat Reservation & Cancellation System
Roll Number: 26011CSEAI0020

Features:
- Initializes 40 seats as available.
- Books a chosen seat or automatically assigns the first free seat.
- Cancels a booking by seat number.
- Searches bookings by passenger name (case-insensitive).
- Displays a visual seat map, booked/available seats, and occupancy percentage.
- Validates seat numbers, duplicate bookings, empty-seat cancellations,
  passenger details, and full capacity.

Note: Booking data is stored in memory and resets when the program closes.
*/

#include <stdio.h>
#include <string.h>
#include <ctype.h>

#define TOTAL_SEATS 40
#define NAME_LENGTH 40

struct Seat {
    int seatNo;
    char passengerName[NAME_LENGTH];
    int age;
    int isBooked;  /* 1 = booked, 0 = available */
};

void initializeSeats(struct Seat seats[]) {
    int i;
    for (i = 0; i < TOTAL_SEATS; i++) {
        seats[i].seatNo = i + 1;
        seats[i].passengerName[0] = '\0';
        seats[i].age = 0;
        seats[i].isBooked = 0;
    }
}

int readInt(const char *prompt, int *value) {
    char line[100], extra;
    printf("%s", prompt);
    if (fgets(line, sizeof(line), stdin) == NULL)
        return 0;
    if (sscanf(line, "%d %c", value, &extra) != 1) {
        printf("Invalid input. Please enter a whole number.\n");
        return 0;
    }
    return 1;
}

void displaySeatMap(const struct Seat seats[]) {
    int i, booked = 0, available;
    printf("\n========== SEAT MAP ==========\n");
    printf("[A] = Available    [B] = Booked\n\n");

    for (i = 0; i < TOTAL_SEATS; i++) {
        printf("%02d[%c]  ", seats[i].seatNo,
               seats[i].isBooked ? 'B' : 'A');
        if ((i + 1) % 5 == 0)
            printf("\n");
        if (seats[i].isBooked)
            booked++;
    }

    available = TOTAL_SEATS - booked;
    printf("\nTotal seats     : %d\n", TOTAL_SEATS);
    printf("Booked seats    : %d\n", booked);
    printf("Available seats : %d\n", available);
    printf("Occupancy       : %.2f%%\n",
           (booked * 100.0) / TOTAL_SEATS);
}

int findFirstAvailableSeat(const struct Seat seats[]) {
    int i;
    for (i = 0; i < TOTAL_SEATS; i++) {
        if (!seats[i].isBooked)
            return i;
    }
    return -1;
}

void bookSeat(struct Seat seats[]) {
    int choice, seatNo, index, age;
    char name[NAME_LENGTH];

    printf("\n1. Choose a seat number\n");
    printf("2. Automatically assign first available seat\n");
    if (!readInt("Choose booking method: ", &choice))
        return;

    if (choice == 1) {
        if (!readInt("Enter seat number (1-40): ", &seatNo))
            return;
        if (seatNo < 1 || seatNo > TOTAL_SEATS) {
            printf("Invalid seat number. Choose between 1 and 40.\n");
            return;
        }
        index = seatNo - 1;
        if (seats[index].isBooked) {
            printf("That seat is already booked. Please choose another.\n");
            return;
        }
    } else if (choice == 2) {
        index = findFirstAvailableSeat(seats);
        if (index == -1) {
            printf("All seats are booked. No seats available.\n");
            return;
        }
        printf("First available seat is %d.\n", seats[index].seatNo);
    } else {
        printf("Invalid booking method.\n");
        return;
    }

    printf("Enter passenger name: ");
    if (fgets(name, sizeof(name), stdin) == NULL)
        return;
    name[strcspn(name, "\n")] = '\0';

    if (name[0] == '\0') {
        printf("Passenger name cannot be empty. Booking cancelled.\n");
        return;
    }

    if (!readInt("Enter passenger age (1-120): ", &age))
        return;
    if (age < 1 || age > 120) {
        printf("Invalid age. Enter an age from 1 to 120.\n");
        return;
    }

    strcpy(seats[index].passengerName, name);
    seats[index].age = age;
    seats[index].isBooked = 1;

    printf("\nBooking successful!\n");
    printf("Passenger : %s\n", seats[index].passengerName);
    printf("Age       : %d\n", seats[index].age);
    printf("Seat No.  : %d\n", seats[index].seatNo);
}

void cancelBooking(struct Seat seats[]) {
    int seatNo, index;

    if (!readInt("Enter seat number to cancel (1-40): ", &seatNo))
        return;
    if (seatNo < 1 || seatNo > TOTAL_SEATS) {
        printf("Invalid seat number. Choose between 1 and 40.\n");
        return;
    }

    index = seatNo - 1;
    if (!seats[index].isBooked) {
        printf("Seat %d is already available; no booking to cancel.\n", seatNo);
        return;
    }

    printf("Cancelled booking for %s (Seat %d).\n",
           seats[index].passengerName, seatNo);
    seats[index].passengerName[0] = '\0';
    seats[index].age = 0;
    seats[index].isBooked = 0;
    printf("Booking cancelled successfully.\n");
}

int equalIgnoreCase(const char first[], const char second[]) {
    int i = 0;
    while (first[i] != '\0' && second[i] != '\0') {
        if (tolower((unsigned char)first[i]) !=
            tolower((unsigned char)second[i]))
            return 0;
        i++;
    }
    return first[i] == '\0' && second[i] == '\0';
}

void searchPassenger(const struct Seat seats[]) {
    char name[NAME_LENGTH];
    int i, found = 0;

    printf("Enter passenger name to search: ");
    if (fgets(name, sizeof(name), stdin) == NULL)
        return;
    name[strcspn(name, "\n")] = '\0';

    if (name[0] == '\0') {
        printf("Name cannot be empty.\n");
        return;
    }

    printf("\n--- Search Results ---\n");
    for (i = 0; i < TOTAL_SEATS; i++) {
        if (seats[i].isBooked &&
            equalIgnoreCase(seats[i].passengerName, name)) {
            printf("Name: %s | Age: %d | Seat: %d\n",
                   seats[i].passengerName, seats[i].age, seats[i].seatNo);
            found = 1;
        }
    }

    if (!found)
        printf("No booking found for '%s'.\n", name);
}

int main(void) {
    struct Seat seats[TOTAL_SEATS];
    int choice;

    initializeSeats(seats);

    do {
        printf("\n===== BUS / TRAIN SEAT RESERVATION SYSTEM =====\n");
        printf("1. Display seat map and occupancy\n");
        printf("2. Book a seat\n");
        printf("3. Cancel a booking\n");
        printf("4. Search passenger by name\n");
        printf("5. Exit\n");

        if (!readInt("Enter your choice: ", &choice))
            continue;

        switch (choice) {
            case 1:
                displaySeatMap(seats);
                break;
            case 2:
                bookSeat(seats);
                break;
            case 3:
                cancelBooking(seats);
                break;
            case 4:
                searchPassenger(seats);
                break;
            case 5:
                printf("Thank you for using the reservation system!\n");
                break;
            default:
                printf("Invalid menu choice. Enter a number from 1 to 5.\n");
        }
    } while (choice != 5);

    return 0;
}
