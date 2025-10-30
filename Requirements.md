# Functional Requirements 
1. The system shall allow an owner to upload information about a specific book, including but not limited to ISBN, description, author, and publisher. 
2. The system shall allow an owner to edit information about a book.
3. The system must track book inventory numbers.
4. The system should recommend books to the user based on past purchases.
5. The system should not recommend books that the user has already purchased.
6. The system shall allow the user to search books using keywords related to book metadata field (e.g.title, author, description, ISBN). 
7. The system shall allow the user to browse the full catalog of books, as well as sort and filter the results by book field. 
8. The system shall allow the user to add one or more books to their shopping cart.
9. The system shall allow the user to remove books from their shopping cart.
10. The system shall allow the user to purchase one or more books from their shopping chart.
11. The system must validate that the user is purchasing a quantity of books greater than zero and less than the number of said book(s) found in the inventory.


# Non-Functional Requirements
Security Requirements

12. The system must use role-based access control to distinguish between owner and user actions.

Performance Requirements

13. The system should return search and filter operations within two seconds under normal load.
14. The system should simulate purchases, including updating the inventory database, within three seconds under normal load.

Technology & Implementation Requirements

15. The system should adhere to coding standards, including unit tests where applicable.
16. The system shall implement Svelte for the front-end application.
17. The system should use Jaccard distance when recommending books to users based on their past purchases. 
