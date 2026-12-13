# ShareNest – Campus Community Sharing Platform

**A Java-Based Terminal Application for Peer-to-Peer Borrowing and Lending**

ShareNest is a community-driven sharing and rental platform designed to make borrowing and lending easier, more accessible and more organised within college campuses.

## 1. About the Project

In everyday campus life, students frequently need items such as calculators, lab coats, books, electronic accessories, project equipment and other essentials for a limited period.

However, purchasing every required item is not always practical or affordable. At the same time, many students already own these items but may not be using them.

This creates a real-life campus problem: **students need temporary access to resources, while useful resources remain unused.**

ShareNest addresses this problem by creating a common platform where students can list items they are willing to lend, discover available items, send rental requests and borrow resources with the owner's approval.

The platform encourages resource sharing, affordability, convenience and a more collaborative campus environment.

## 2. Key Features

### User Authentication
- User registration and login.
- Secure password hashing.
- Phone number collection and profile updates.
- Separate administrator access.

### Item Listing and Management
- List items with names, categories, descriptions and rental prices.
- Browse all available items.
- Search items by name, category or description.
- View personal listings.
- Update or remove eligible listings.

### Rental Request and Approval System
- Customers can send rental requests by selecting an item and rental duration.
- Owners can view incoming requests.
- Owners can accept or reject rental requests.
- Customers can track request statuses:
  - PENDING – Request sent.
  - ACCEPTED – Owner approved the request.
  - REJECTED – Owner declined the request.
  - ACTIVE – Item picked up and rental started.
  - RETURNED – Item successfully returned.

### Owner–Customer Contact
- Phone numbers are collected during registration.
- Customer contact details are available to the owner for incoming requests.
- Owner contact details are shared with the customer after request acceptance.
- Phone numbers are not publicly displayed while browsing items.

### Rental and Payment Management
- Rental duration begins only after physical pickup is confirmed.
- 50% advance amount is calculated for collection at pickup.
- The first hour is charged at the listed rental price.
- Each additional hour costs ₹50.
- Late returns include a fixed ₹50 fee plus ₹50 for every started hour of delay.
- Final rental amount is calculated after the item is returned.

*Note: Payment entries are recorded in the application. The project does not currently integrate an online payment gateway; advance and final payments are intended to be handled physically.*

### Borrowing History
- View previous and current rental requests.
- Track rental duration and status.
- View borrowing and return details.
- Export borrowing history into CSV format.

### Admin Dashboard
- Dedicated administrator access.
- Overview of platform activity.
- Monitoring of pending requests, active borrowings and overdue rentals.

## 3. Technology Stack

| Technology | Purpose |
|---|---|
| Java 17 | Core application development |
| MySQL | Relational database management |
| JDBC | Database connectivity |
| Maven | Project and dependency management |
| SQL | Database creation and operations |
| VS Code | Development environment |

## 4. ## 4. Project Structure

```text
ShareNest/
│
├── src/
│   └── main/
│       ├── java/
│       │   └── in/
│       │       └── sharenest/
│       │           ├── Main.java
│       │           │
│       │           ├── db/
│       │           │   └── Database.java
│       │           │
│       │           ├── model/
│       │           │   ├── User.java
│       │           │   └── Item.java
│       │           │
│       │           ├── service/
│       │           │   ├── AuthService.java
│       │           │   ├── ItemService.java
│       │           │   ├── BorrowingService.java
│       │           │   └── HistoryService.java
│       │           │
│       │           └── util/
│       │               ├── PasswordUtil.java
│       │               └── CsvExporter.java
│       │
│       └── resources/
│           └── db.properties.example
│
├── database.sql
├── pom.xml
├── README.md
└── .gitignore
```

## 5. Database Design

ShareNest uses MySQL to store and manage application data.

The database contains four main tables:

- **users:** Stores user details, phone numbers, password hashes and roles.
- **items:** Stores item information, owner details, rental prices and availability.
- **borrowings:** Stores rental requests, approval status, rental duration, pickup and return information, and calculated amounts.
- **payments:** Stores advance and final payment records.

The tables are connected using primary keys and foreign key relationships to maintain data consistency.

## 6. Application Workflow

The basic rental process follows these steps:

1. A student registers or logs into ShareNest.
2. An owner lists an item with its details and rental price.
3. Another student browses or searches for the required item.
4. The interested student sends a rental request.
5. The owner reviews the request and accepts or rejects it.
6. Once accepted, the customer receives the owner's contact number.
7. The owner confirms physical pickup, and the rental timer begins.
8. The advance amount is recorded.
9. After the rental period, the customer returns the item.
10. The application calculates the final amount, including any applicable late fee, and updates the borrowing history.

## 7. How to Run the Project

### Prerequisites

Make sure the following are installed:

- Java Development Kit (JDK 17 or above)
- MySQL Server
- Apache Maven
- Visual Studio Code (or another Java-compatible IDE)

### Step 1: Clone the Repository


git clone https://github.com/g5-0740/ShareNest.git

### Step 2: Open the Project

cd ShareNest

Open the project folder in VS Code.

### Step 3: Set Up the Database

1. Start your MySQL server.
2. Open MySQL Workbench.
3. Execute the SQL commands provided in `database.sql`.
4. Make sure the database and required tables are created successfully.

### Step 4: Configure Database Credentials

Create a file named `db.properties` inside:

src/main/resources/

Add your local MySQL configuration:

db.url=jdbc:mysql://localhost:3306/sharenest_cli?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=Asia/Kolkata
db.username=root
db.password=YOUR_MYSQL_PASSWORD

Replace the placeholder with your own local MySQL password.

**Important:** Never upload your actual `db.properties` file or database password to GitHub.

### Step 5: Compile the Project

Open the VS Code terminal and execute:

mvn clean compile

### Step 6: Run ShareNest

mvn exec:java "-Dexec.mainClass=in.sharenest.Main"

The ShareNest terminal application will start, and you can register, log in and explore its features.

## 8. Future Enhancements

Some possible improvements for future versions include:

- Graphical user interface for a better user experience.
- Online payment gateway integration.
- In-app notifications for rental requests and approvals.
- Ratings and reviews for borrowers and owners.
- Rental cancellation and dispute management.
- Improved item availability and reservation tracking.

## 9. Project Objective

ShareNest aims to promote a culture of sharing within college campuses by making everyday resources accessible without requiring every student to purchase them individually.

It demonstrates how software development and database management can be used to address a practical, real-world problem through a structured and user-friendly solution.


**ShareNest – Share More. Spend Less. Grow Together.**
