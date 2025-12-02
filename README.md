# webproject
a) explain the abstract, functional and non functional requirnments of book system
b) construct a sequence diagram for book bank system
c) illustrate the monitoring of a project through nagios
d) illustrate the scaling of a container named mysql through Kubernetes
a) Abstract, Functional, and Non-Functional Requirements of a Book Bank System
1. Abstract Requirements

These are high-level statements describing what the system must achieve, without specifying details of implementation.

The system should allow students to borrow and return books from the book bank.

The system should maintain records of available books and issued books.

The system should help administrators manage book inventory and student accounts.

The system should ensure fair distribution of books among eligible students.

The system should provide search and retrieval of book information.

2. Functional Requirements

These define what the system should do—the actions, behaviors, and functions.

User/Student Functions

Students must be able to register and log in.

Students can search for books by title, author, subject, or ISBN.

Students can request a book from the book bank.

Students can view the status of issued books.

Students can renew or return issued books.

Admin Functions

Admin can add, update, or delete book records.

Admin can approve or reject book issue requests.

Admin can manage student accounts.

Admin can track book issuance and returns.

Admin can generate reports (e.g., issued books, overdue books).

System Functions

The system should verify user identity during login.

The system should update book availability when issued or returned.

The system should generate alerts for overdue returns.

The system should maintain a transaction history for each student.

3. Non-Functional Requirements

These describe how the system should behave—performance, usability, reliability, etc.

Performance Requirements

The system should handle up to X concurrent users without performance degradation.

Book search results should appear within 2 seconds.

Usability Requirements

The user interface must be easy to navigate for both students and administrators.

System should be accessible on desktop and mobile devices.

Security Requirements

All user data must be encrypted during transmission.

Only authorized users can access sensitive data like student records.

System should enforce strong passwords for accounts.

Reliability Requirements

The system should maintain 99% uptime.

Data backup should occur daily.

Scalability Requirements

The system should be able to accommodate an increased number of students and books as the institution grows.

Maintainability Requirements

System should allow easy updates and modifications.

Errors should be logged and diagnosable.
