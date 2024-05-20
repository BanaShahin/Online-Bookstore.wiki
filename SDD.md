# Table of content

1. [Introduction](#Introduction)
   * [Purpose](#Purpose)
   * [Scope](#Scope)

2. [System Architecture](#System-Architecture)
   * [Overview](#Overview)
   * [Components](#Components)
   * [Interactions](#Interactions)


3. [Design Patterns and Principles](#Design-Patterns-and-Principles)

   * [Design Patterns](#Design-Patterns) 
   * [Principles](#Principles)

4. [Data Design](#Data-Design)
   * [Database Schema](#Database-Schema)

5. [User Interface Design](#User-Interface-Design)
   * [Wireframes](#Wireframes)
   * [Navigation](#Navigation)
   * [UI Components](#UI-Components)

6. [Dependencies](#Dependencies)
  
   * [External Libraries](#External-Libraries)
   * [Services](#Services)


***

# Introduction
   ### Purpose
  this software design document will describe the architecture, designs, interfaces and APIs used in this online bookstore 

   ### Scope
 our goal is to provide a media where people can buy books either digital stored on a personal library provided in our store, or physical in which they could get it delivered to them. 
 The shop would make it easier for the user to find and read the desired books wherever and whenever they want on their phone or any other electronic device linked to the internet while also being comfortable with the colors and design of the website.
   

***

# System Architecture
   ### Overview

![](https://github.com/BanaShahin/Online-Bookstore/blob/main/component%20Diagram(1).png)

   ### Components

![](https://github.com/BanaShahin/Online-Bookstore/blob/main/bookstore%20classdiagram.png)

   ### Interactions

![](https://github.com/BanaShahin/Online-Bookstore/blob/main/Sequence%20diagram2.drawio.png)
      
## Participants:

   * Customer: The actor who interacts with the system.

   * BookStore: The main component that manages the bookstore's operations.

   * Cart: The component responsible for handling the shopping cart.

   * Payment: The component responsible for processing payments.

   * CustomerLibrary: The component that stores the customer's purchased books.

## Scenario Steps:
1. Login:

    * The Customer log into the BookStore system.

1. Check Products:

    * The Customer checks the available products in the BookStore.

1. Add to Cart:

    * The Customer adds products to their Cart. This action is likely repeated for multiple products (represented by the loop in the diagram).

1. Checkout:

    * After adding the desired products to the cart, the Customer proceeds to checkOut.

1. Send Payment Information:

    * The BookStore sends payment information to the Payment component to process the payment.

1. Process Payment:

    * The Payment component processes the payment. Upon successful payment processing, it sends a paymentConfirmation back to the BookStore.

1. Store Book:

    * Once the payment is confirmed, the BookStore stores the purchased book in the CustomerLibrary.

***
# Design Patterns and Principles
   ### Design Patterns 
*  Observer

    *  when an order is placed, observers can be notified to update inventory, send confirmation emails, or trigger other related processes.

*  MVC

    * This pattern is particularly useful for online applications as it promotes separation of concerns, making the system more modular and easier to 
 maintain.
    


  ### Principles

*  Modularity

    * Implement microservices for different functionalities like user management, book catalog, cart, orders, and payments. This allows independent development, testing, deployment, and scaling.


*  Security

   * Implement authentication and authorization mechanisms, use secure communication protocols (HTTPS), and ensure proper validation and sanitization of inputs. The Payment Service should adhere to PCI DSS standards.

*  Performance Efficiency

   * Optimize database queries, use caching mechanisms for frequently accessed data like the Book Catalog


***
# Data Design
   ### Database Schema
![](https://github.com/BanaShahin/Online-Bookstore/blob/main/Data%20model.drawio.png)
 
***
# User Interface Design
   ### Wireframes
![](https://github.com/BanaShahin/Online-Bookstore/blob/main/tmp_def996b8-de04-4158-8457-928d64862f21.png)

![](https://github.com/BanaShahin/Online-Bookstore/blob/main/tmp_e9cc6065-1bf7-4bc0-b300-4cc8a989b9cd.png)
   
   ### UI Components
![](https://github.com/BanaShahin/Online-Bookstore/blob/main/Screenshot%202024-05-20%20133720.png)
![](https://github.com/BanaShahin/Online-Bookstore/blob/main/Screenshot%202024-05-20%20133734%20(1).png) ![](https://github.com/BanaShahin/Online-Bookstore/blob/main/Screenshot%202024-05-20%20133743.png)

![](https://github.com/BanaShahin/Online-Bookstore/blob/main/Screenshot%202024-05-20%20133750.png)
![](https://github.com/BanaShahin/Online-Bookstore/blob/main/Screenshot%202024-05-20%20133757.png)

![](https://github.com/BanaShahin/Online-Bookstore/blob/main/Screenshot%202024-05-20%20133818%20(1).png)
![Screenshot 2024-05-20 133803](https://github.com/BanaShahin/Online-Bookstore/assets/94257874/4e850c00-79ac-4a49-98f2-02dc9806c70b)

***
# Dependencies
   ### External Libraries
<ol><li>Frontend Frameworks:</li>
<ul><li>React.js or Vue.js: For interactive user interfaces and managing state.</li>
<li>Bootstrap or Materialize CSS: For responsive and mobile-first design, ensuring the site looks great on all devices.</li></ul

<li>Backend Frameworks:</li>
<ul><li>Django or Flask (Python):  robust tools for building web applications, handling user authentication, and managing databases.</li></ul>
</ol>

   ### Services

<ol>
<li>Content delivery API</li>

<ul><li>Example: Amazon S3 (Simple Storage Service)</li>
<ul>
<li>secure storage and distribution of digital content, such as e-books.</li>

<li>Allows customers to access and download purchased digital products from their private library.</li>

<li>Ensures the integrity and availability of digital content while protecting against unauthorized access.</li>
</ul></ul>

<li>Book Metadata API:
<ul><li>Example: Google Books API</li>
<ul><li>Provides comprehensive book information such as titles, authors, descriptions, and cover images.</li>
<li>Enhances the browsing experience and search functionality on the website by enriching the product catalog with accurate and up-to-date book data.
</li></ul>
</ul>
</li>

<li>User Authentication API:
<ul><li>Example: Auth0</li>
<ul>
<li>Enables secure user authentication and authorization.</li>
<li>Allows customers to create accounts, log in securely, and manage their profiles.</li>
<li>Protects sensitive user information and ensures that only authorized users can access certain features or content.</li>
</ul>
</ul>
</li>

<li>Inventory Management API:
<ul><li>Example: Shopify API</li>
<ul>
<li>Helps manage book inventory in real-time, tracking stock levels, and availability.</li>
<li>Streamlines order fulfillment processes and minimizes the risk of overselling or stockouts.</li>
<li>Synchronizes inventory data with external systems to maintain accurate stock information across multiple channels.
</li>
</ul>
</ul>
</li>

<li>Payment Gateway API:
<ul><li>Example: Stripe API</li>
<ul>
<li>Enables secure online transactions, allowing customers to purchase books and other products.</li>
<li>Processes payments securely and efficiently, supporting various payment methods.</li>
<li>Provides a seamless checkout experience for customers, enhancing conversion rates and revenue.</li>
</ul>
</ul>
</li>

<li>Recommendation Engine API:
<ul><li>Example: Amazon Personalize</li>
<ul>
<li>Analyzes customer preferences and behavior to provide personalized book recommendations.</li>
<li>Enhances product discovery, increases cross-selling opportunities, and improves customer engagement and satisfaction.</li>
<li>Helps customers discover new books based on their interests and browsing history.</li>
</ul>
</ul>
</li>
</ol>