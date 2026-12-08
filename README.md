# 🚆 Railway Waiting-List Manager

## 📌 Project Overview

The **Railway Waiting-List Manager** is a Python-based mini project that simulates a railway ticket reservation system. It manages confirmed seat bookings, ticket cancellations, and waiting-list passengers using basic Python data structures.

The system automatically assigns a vacant seat to the first passenger in the waiting list whenever a confirmed ticket is cancelled.

## 🎯 Objectives

- To implement a queue-based waiting-list management system.
- To manage confirmed railway seat reservations.
- To handle ticket cancellations efficiently.
- To automatically allocate cancelled seats to waiting passengers.
- To understand and apply the FIFO (First In, First Out) principle.

## 🛠️ Technologies Used

- **Programming Language:** Python
- **Data Structures:** Dictionary and Queue
- **Module:** `collections`
- **Function:** `deque`

## ⚙️ Features

1. **Ticket Booking:** Allows passengers to book available seats.
2. **Waiting List Management:** Adds passengers to the waiting list when all confirmed seats are occupied.
3. **Ticket Cancellation:** Allows passengers to cancel their confirmed tickets.
4. **Automatic Seat Allocation:** Assigns vacant seats to the first passenger in the waiting queue.
5. **Passenger Status Display:** Displays confirmed passengers and waiting-list details.
6. **Unique Passenger IDs:** Assigns an ID to each passenger.

## 🧠 Data Structures Used

### 1. Dictionary

A dictionary stores confirmed passenger details using seat numbers as keys and passenger names as values.

Example:
```python
confirmed = {
    1: "Arun",
    2: "Priya",
    3: "Rahul"
}
```

### 2. Queue (Deque)

A queue stores passengers waiting for confirmed seats.

The project follows the **FIFO (First In, First Out)** principle, ensuring that the passenger who joins the waiting list first receives the next available seat.

Queue operations:
- `append()` – Adds a passenger to the waiting list.
- `popleft()` – Removes the first passenger from the waiting list.

## 🔄 Working of the Project

1. The passenger enters their name to book a ticket.
2. The system checks whether confirmed seats are available.
3. If a seat is available, the ticket is confirmed.
4. If all seats are occupied, the passenger is added to the waiting list.
5. When a confirmed passenger cancels their ticket, the seat becomes available.
6. The system checks the waiting queue.
7. If passengers are waiting, the first passenger is automatically assigned the vacant seat.
8. The updated booking and waiting-list status is displayed.

## ▶️ How to Run the Project

**Step 1:** Clone the repository.

```bash
git clone <your-repository-url>
```

**Step 2:** Navigate to the project folder.

```bash
cd Railway-Waiting-List-Manager
```

**Step 3:** Run the Python program.

```bash
python main.py
```

**Note:** Python 3 is required. The `collections` module is part of Python's standard library, so no additional package installation is needed.

## 📋 Main Menu

The program provides the following options:

```text
===== RAILWAY WAITING-LIST MANAGER =====

1. Book Ticket
2. Cancel Ticket
3. Display Status
4. Exit

Enter your choice:
```

## 📚 Concepts Learned

- Python functions
- Dictionaries
- Queues and Deques
- FIFO principle
- Conditional statements
- Loops
- Global variables
- Tuple unpacking
- Basic passenger and seat management

## 🚀 Future Enhancements

- Add passenger details such as age and contact information.
- Allow cancellation using passenger IDs.
- Store booking information permanently using a database.
- Add multiple trains and different seat categories.
- Develop a graphical user interface for easier interaction.

## 👩‍💻 Project Type

Academic Mini Project

**Domain:** Data Structures and Python Programming

---

*This project demonstrates the practical application of the Queue data structure in a real-world railway reservation scenario.*
