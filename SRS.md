 # Table of content
1. [Introduction](#Introduction)
1. [Actors/Roles](#Actors/Roles)
1. [Context diagram](#Context-Diagram)
1. [useCase diagram](#useCase-Diagram)
1. [Functional requirements](#Functional-requirements)
1. [Quality Attributes](#Quality-Attributes)
1. [Constraints](#Constraints)
1. [Assumptions](Assumptions)
# Introduction
***
We all love reading. However having physical books can be challenging for some people, be it from knowing a trusted vendor who sells the needed books or the space required to store these books, but some people also like keeping physical books with them as well.
The primary purpose of this program is to give the customer a platform to buy books and chose if they want  to either add their newly purchased book into an online library or order a delivery  of a physical book.
keep in mind that the store needs to be compelling shows most of the books especially the ones with high demand while keeping a neat area that will be the digital library
***

# Actors/Roles

 HR: helps customers if they face a problem.

 customers: individuals looking to buy a book.

# Context Diagram

![](https://github.com/BanaShahin/Online-Bookstore/blob/main/contextdiagram.png)


 ## * description
# useCase Diagram

![](https://github.com/BanaShahin/Online-Bookstore/blob/main/usecase%20diagram(bookstore).png)

 ## useCase specification

|Use Case Specification: Place Order|
| ------------- |
|Use Case ID:4|
|Description:  
 This use case describes the process a customer follows to place an order for selected books in the online bookstore.|
|Actor(s):<ul><li>Customer</li></ul>|
|Preconditions:
The customer must be logged into the system.
The customer has selected one or more books to purchase.|
|Main Flow:<ol><li>Customer selects books from the available list and adds them to the cart.</li><li>Customer reviews the cart and proceeds to checkout.</li><li>The system displays the checkout page with the list of selected books and the total price.</li><li>Customer provides or confirms the shipping address and selects the preferred shipping method.</li><li>Customer chooses a payment method and provides the necessary payment details.</li><li>The system processes the payment through the selected payment gateway.</li><li>Upon successful payment, the system creates the order and assigns it a unique order ID.</li><li>The system sends an order confirmation email to the customer's registered email address.</li><li>The system updates the inventory to reflect the ordered quantities.</li><li>The system displays an order confirmation page to the customer with the order details.</li></ol>|
|Postconditions:<ul><li>An order is successfully placed.</li><li>The order confirmation is sent to the customer.</li><li>The order details are recorded in the system for processing.</li></ul>|
|Alternative Flows:|
|---|
|A1: Payment Failure<ul><li>If the payment fails, the system displays an error message.</li><li>Customer is prompted to re-enter payment details or choose an alternative payment method.</li><li>Steps 6-9 from the Basic Flow are repeated.</ul>|
|A2: Cart Modification<ul><li>Customer decides to modify the cart before checkout.</li><li>Customer updates the cart by adding or removing books.</li><li>Steps 2-9 from the Basic Flow are repeated.</ul>|


# Functional requirements
1. the user shall register to the website.
1. the user shall login to the website.
1. 1. the user shall enter a valid username.
1. 1.  the user shall enter a valid password.
1. the system shall display a search bar for search books , authors .
1. the system shall display a categories for books.
1. the system shall display all books belong to this category.
1. the system shall display an option for add books.
1. the system shall display the cart page for the customer.
1. the system shall display checkout process for the order ( price , amount ).
1. the user shall enter the delivery location to checkout order .

1. the admin shall log in to the website.
1. the admin shall validation or nonvalidating user account.
1. the admin shall update , delete , add books in website.
1. the admin shall be able to view and manage orders. 

 

# Quality Attributes  
1. the website should have a simple design that would help sooth the customer's mind.
2. the website shall have easy navigation and search features for the books in both the store and virtual library.
3. the website shall be secure of any data leaks or hacks on the user's account.
4. The website shall ensure accessibility features for users with disabilities, such as audio books.

# Constraints
1. keep in mind the ideologies and traditions of the country 
2. compatible on all devices 
3. books should be around the same price as buying from a normal store



# Assumptions
1. The target audience includes potential clients interested in reading, and students looking for books to help with their studies 
1. users are familiar with online shopping 


