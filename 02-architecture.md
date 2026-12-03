HOSTEL LAUNDRY SERVICE MANAGEMENT SYSTEM

1. Shape of the System and Reason for the Decision

The Hostel Laundry Service Management System will use a client-server architecture.

In this architecture, users interact with the system through a frontend interface, while the backend processes requests and communicates with the database.

The system will have three main parts:

* Frontend: This is the interface used by students and laundry staff to access the system.
* Backend: This handles the system’s operations, processes requests, manages laundry orders, and controls access to information.
* Database: This stores important information such as student details, laundry orders, payment records, and order statuses.

We chose this architecture because it separates the user interface, application logic, and data storage. This makes the system easier to maintain, update, and expand as more users begin to use it.

It also allows students to access the service without directly interacting with the database.

2. Database Decision and Hosting Plan

Database Decision

We propose using PostgreSQL as the database management system.

PostgreSQL is a relational database that stores information in organised tables. It is suitable for this project because the system will manage different types of related information.

The proposed database tables include:

1. Users: Stores student and staff information.
2. Laundry Orders: Stores details of laundry requests.
3. Order Items: Stores information about the clothes included in each order.
4. Payments: Stores payment details and payment status.
5. Order Status: Keeps track of the progress of laundry orders.

PostgreSQL is a good choice because it supports relationships between tables, helps maintain data accuracy, and supports reliable transactions.

Database Hosting Plan

We propose hosting the PostgreSQL database using a managed cloud database service such as Supabase.

This will allow the development team to access the database online without having to maintain a physical database server.

The hosting service will provide database management, backups, and access from the backend application.

The backend will connect securely to the database using environment variables so that database credentials are not exposed in the source code.

3. What to Buy and What to Build

The project will combine existing services with features developed by our team.

What We Plan to Buy or Use as Existing Services

* Cloud database hosting: We plan to use a managed PostgreSQL hosting service such as Supabase.
* Application hosting: We can use a cloud platform to host the backend application.
* Payment processing: If online payments are required, we can integrate an existing payment provider instead of building a payment processing system ourselves.
* Domain name: A domain name can be purchased if the system needs a public web address.

Using existing services will reduce development time and allow the team to focus on the main features of the system.

What We Plan to Build

Our team will develop the main features that are specific to hostel laundry operations.

These include:

1. User Management: Students and laundry staff will be able to access the system according to their roles.
2. Laundry Order Management: Students will be able to submit laundry requests.
3. Order Tracking: Students will be able to check the current status of their laundry orders.
4. Order Management Dashboard: Laundry staff will be able to view and manage submitted orders.
5. Payment Records: The system will record payment information and payment status.
6. Notifications: Users can receive updates when the status of an order changes.

We will build these features ourselves because they represent the main purpose of the Hostel Laundry Service Management System.

4. Conclusion

The proposed system will use a client-server architecture with PostgreSQL as its database. A managed cloud service such as Supabase will be considered for database hosting.

The team will build the main laundry management features while using existing services for hosting and other functions that do not need to be developed from scratch.

This approach will help make the system organised, maintainable, and suitable for future improvements.