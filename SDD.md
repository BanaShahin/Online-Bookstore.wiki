# Table of content

1. [Introduction](#Introduction)
   * [Purpose](#Purpose)
   * [Scope](#Scope)

***

2. [System Architecture](#System-Architecture)
   * [Overview](#Overview)
   * [Components](#Components)
   * [Interactions](#Interactions)

***
3. [Design Patterns and Principles](#Design-Patterns-and-Principles)

   * [Design Patterns](#Design-Patterns) 
   * [Principles](#Principles)

***
4. [Data Design](#Data-Design)
   * [Database Schema](#Database-Schema)
   * [Data Flow Diagrams](#Data-Flow-Diagrams)

***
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
 A store that looks good with easy navigations and functionality with security system that makes sure no personal data belonging to the users is leaked. while also providing a virtual library that stores all the books purchased by the user.  
   ### Components
* UI/UX 
* security measures
* Product catalog
* filtering operations
* library management
* shopping cart
* checkout 

   ### Interactions
![](https://github.com/BanaShahin/Online-Bookstore/blob/main/Sequence%20diagram2.drawio.png)
      

***
# Design Patterns and Principles
   ### Design Patterns 
*  Observer

*  MVC

*  Microservices Architecture

*  Repository Pattern


  ### Principles

*  Modularity

*  Single Responsibility Principle

*  Scalability

*  Reusability

*  Security

*  Performance Efficiency

*  User-Centered Design

*  Maintainability

***
# Data Design
   ### Database Schema
![](https://github.com/BanaShahin/Online-Bookstore/blob/main/Data%20model.drawio.png)
   ### Data Flow Diagrams
![](https://github.com/BanaShahin/Online-Bookstore/blob/main/UntitledDataflow%20Figma.png)
DFD Description 
<ol>
<li>Customer initiates a book search through the Search Books process.
<ul> <li>The Search Books process queries the Book Catalog data store to retrieve relevant book details.</li>  <li>search results are provided back to the Customer.</li> </ul>
</li>
<li>Customer selects books and adds them to the cart via the Add to Cart process.
<ul> <li>The Add to Cart process updates the Cart data store with the selected items.</li> </ul>
</li>
<li>
<ul> <li>The Checkout process retrieves items from the Cart data store.</li><li>It then creates an order entry in the Orders data store.</li> </ul>
</li>
<li>Customer makes a payment using the Make Payment process.
<ul> <li>The Make Payment process sends payment information to the Payment Info data store.</li> <li>The Payment Info data store forwards this information to the Payment Gateway.</li> </ul>
</li>
<li>Payment Gateway processes the payment and sends a confirmation back to the Payment Info data store.
<ul> <li>The Payment Info data store updates the payment status and confirms the transaction.</li> <li>Upon successful payment, the Customer Library data store is updated with the new books purchased by the Customer.</li> </ul>
</li>
 </ol>

***
# User Interface Design
   ### Wireframes
![](https://github.com/BanaShahin/Online-Bookstore/blob/main/tmp_def996b8-de04-4158-8457-928d64862f21.png)

![](https://github.com/BanaShahin/Online-Bookstore/blob/main/tmp_e9cc6065-1bf7-4bc0-b300-4cc8a989b9cd.png)
   ### Navigation

   ### UI Components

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