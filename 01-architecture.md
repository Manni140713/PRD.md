HOSTEL LAUNDRY SERVICE MANAGEMENT SYSTEM

01 – BACKEND ARCHITECTURE

1. Architectural Layer and Step/:

Architectural Style: Three-Tier Architecture

The Hostel Laundry Service Management System will use a Three-Tier Architecture. This architecture separates the application into three major layers: Presentation Layer, Application Layer, and Data Layer.

Each layer performs a specific function and communicates with the other layers to ensure that the system operates effectively.

1.1 Presentation Layer

This is the layer through which users interact with the system.

It will provide interfaces for:

* Students who want to submit and monitor laundry orders.
* Laundry staff who receive, process, and update orders.
* Administrators who manage users and monitor system activities.

1.2 Application Layer

This layer handles the main operations and business logic of the system.

Its responsibilities include:

* Processing laundry orders.
* Managing student accounts.
* Tracking laundry order status.
* Managing payment records.
* Validating user information.
* Sending order notifications.

1.3 Data Layer

This layer is responsible for storing, retrieving, and managing system information.

The information includes:

* Student details.
* Laundry staff information.
* Laundry orders.
* Payment records.
* Order status and history.

The application layer communicates with the data layer whenever information needs to be stored or retrieved.

1.4 System Workflow

1. A student logs into the system.
2. The student submits a laundry order.
3. The application layer validates and processes the order.
4. The order information is stored in the database.
5. Laundry staff receive and process the order.
6. The order status is updated as the laundry progresses.
7. The student checks the order status through the system.

2. Backend Components

The backend will consist of the following components:

2.1 Authentication and Authorization

This component manages user login and registration. It ensures that only authorized users can access specific system features.

2.2 User Management

This component manages student, laundry staff, and administrator accounts. It handles user information and account updates.

2.3 Laundry Order Management

This component allows students to create laundry orders and enables staff to view and manage submitted orders.

2.4 Order Tracking

This component allows students and laundry staff to monitor the progress of laundry orders.

Possible order statuses include:

* Pending
* Received
* Processing
* Ready for Collection
* Collected

2.5 Payment Management

This component manages laundry payment records and allows the system to track payment status.

2.6 Notification Management

This component provides notifications when important changes occur, such as when an order is received, processed, or ready for collection.

2.7 Database Communication

This component handles communication between the backend application and the database. It ensures that information can be stored, retrieved, updated, and deleted when necessary.

3. Technology Choice and Justification

3.1 Programming Language: JavaScript

JavaScript was selected as the primary programming language for the backend development of the Hostel Laundry Service Management System.

Reasons for choosing JavaScript include:

* It supports backend development through Node.js.
* It allows developers to use one programming language for both frontend and backend development.
* It has a large developer community and extensive documentation.
* It supports asynchronous operations.
* It provides access to different libraries and development tools.

3.2 Runtime Environment: Node.js

Node.js will be used to execute JavaScript outside the browser.

It is suitable for this project because:

* It supports asynchronous and event-driven operations.
* It can handle multiple incoming requests efficiently.
* It is suitable for applications that require frequent communication between users and the server.

3.3 Backend Framework: Express.js

Express.js is proposed as the backend framework for building the application’s server and API endpoints.

Reasons for choosing Express.js include:

* It simplifies backend development.
* It makes API development easier.
* It supports middleware for authentication and request validation.
* It provides a flexible structure for organizing backend routes and controllers.

4. Conclusion

The Hostel Laundry Service Management System will adopt a Three-Tier Architecture consisting of the Presentation Layer, Application Layer, and Data Layer.

JavaScript, supported by Node.js and Express.js, will be used for backend development.

This architectural approach will help organize the system, separate responsibilities, simplify maintenance, and support the management and tracking of laundry orders within the hostel.