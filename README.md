# Restaurant Reservation Management System

A console-based restaurant reservation and order management 
system built in C for Lillian Cook Shop. Manages customer 
reservations, food ordering, billing, and revenue reporting.

## Features
- Customer registration with phone number validation
- 4 table sizes: tables for 2, 5, 6, and 10 guests
- Special occasion tracking (Birthday, Celebration, or custom)
- Payment method selection: Cash or Card
- Full food ordering system with 8 menu items
- Automatic bill generation per customer
- Revenue tracking (weekly and monthly)
- Most popular menu item detection
- View all current reservations with status
- Reservation confirmation and cancellation
- File persistence across 3 files:
  - `reservations.txt` — confirmed reservation records
  - `bills.txt` — itemized customer bills
  - `reports.txt` — weekly and monthly revenue reports

## Tech Stack
- Language: C
- Storage: Text file I/O (fprintf/fscanf)
- Data Modeling: Nested Structs and Enums
- Input Validation: Phone number, quantity, and menu range checks

## Menu Items
1. Tambourine chicken with mashed potatoes — $1,575.00
2. Glazed turkey with french rice — $1,850.00
3. Fish and Chips — $1,250.00
4. Calamari with wakame sauce — $2,200.00
5. Rice and peas with fried chicken — $1,500.00
6. Escovitch fish with bammy — $900.00
7. Rice and peas with curry goat — $2,000.00
8. Chicken chow mein — $1,500.00

## How to Run
1. Compile: gcc restaurant.c -o restaurant
2. Run: ./restaurant

## Project Structure
- `Add_user()` — collects and validates customer information
- `Confirm_reservation()` — confirms and saves reservation to file
- `Cancel_reservation()` — cancels reservation and restores table availability
- `Place_food_order()` — interactive menu ordering system
- `Generate_bill()` — calculates and saves itemized bill to file
- `View_reservations()` — displays all current reservations with status
- `Generate_reports()` — produces revenue and popularity reports

## Author
Kay-Ann Green( group project) Programming 2 — github.com/Kay-Ann14
