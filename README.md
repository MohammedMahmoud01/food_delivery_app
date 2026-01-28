## Business Requirements Specification (BRS)

### 1. Project Overview

The **Restaurant Browsing and Ordering System** is a digital marketplace designed to bridge the gap between hungry customers and local restaurants. The system aims to provide a seamless, end-to-end experience—from discovering a meal to secure payment and delivery tracking.

### 2. Business Objectives

* **Market Reach:** Enable restaurants to reach a wider customer base through an online presence.
* **Operational Efficiency:** Automate the order-taking process to reduce manual errors and overhead.
* **Customer Satisfaction:** Provide a convenient, transparent, and fast way for users to order food.
* **Data Integrity:** Ensure secure payment processing and accurate delivery logistics through third-party integrations.

### 3. Stakeholders

* **Customers:** Primary users who browse, order, and pay.
* **Restaurants (Admin):** Entities that manage menus and fulfill orders.
* **Payment Gateway:** Third-party system handling financial transactions.
* **Delivery Service:** Third-party system or internal fleet managing the logistics of transport.

---
### Use Case Diagram
 ![Use Case Diagram](docs/diagrams/Order_System/use_case/use_case.svg) 
---

## 4. Functional Requirements (FR)

These describe **what** the system must do.

| ID | Feature | Functional Requirement |
| --- | --- | --- |
| **FR1** | **Identity** | The system shall allow users to register, log in, and manage profiles. |
| **FR2** | **Discovery** | The system shall provide a searchable and filterable list of restaurants. |
| **FR3** | **Menu Interaction** | The system shall display real-time menu items, prices, and descriptions. |
| **FR4** | **Cart Logic** | The system shall allow users to add/remove items and calculate totals (tax/fees). |
| **FR5** | **Checkout** | The system shall capture delivery addresses and initiate the payment flow. |
| **FR6** | **Payment** | The system shall integrate with a Gateway to authorize and capture funds. |
| **FR7** | **Logistics** | The system shall notify the Delivery Service upon order confirmation. |
| **FR8** | **Management** | The system shall allow Admins to override order statuses and monitor site traffic. |

---

## 5. Non-Functional Requirements (NFR)

These describe **how** the system should perform.

* **Usability:** The interface should be intuitive enough that a first-time user can complete an order in under 3 minutes.
* **Availability:** The system should have an uptime of **99.9%**, especially during peak lunch and dinner hours.
* **Security:** All payment data must be encrypted via SSL, and the system must be PCI-DSS compliant.
* **Scalability:** The system must support up to 1,000 concurrent users without degradation in performance.
* **Performance:** Search results and menu pages should load in under **2 seconds**.

---

## 6. Detailed Feature & Functionality List


## 1️⃣ User Management & Authentication

### Functionalities:

* User registration via email
* Secure user login and logout
* Forgot password and password reset
* Credential validation
* Session management
* Profile management (update name, contact details)
* Manage saved delivery addresses
* Handle invalid login attempts
* Optional social login (SSO)
* Social Media Authentication

---

## 2️⃣ Restaurant Browsing & Discovery

### Functionalities:

* View list of available restaurants
* Search restaurants by name or keyword
* Filter restaurants by cuisine type
* Sort restaurants by rating or popularity
* View restaurant details (location, ratings)
* Automatic restaurant availability status (Open/Closed based on operating hours)

---

## 3️⃣ Menu Viewing & Item Customization

### Functionalities:

* View restaurant menus
* Browse food categories
* View food item details (price, description, images)
* Check item availability
* View special offers and deals
* Customize food items (e.g., extra cheese, no onions)

---

## 4️⃣ Cart Management (Smart Cart & Checkout)

### Functionalities:

#### Add to Cart

* Add selected food items to cart
* Select item quantity
* Validate item availability
* Calculate item subtotal

#### Modify Cart

* Increase or decrease item quantity
* Remove items from cart
* Update cart total dynamically
* Clear cart if required
* Persist cart data across sessions (cart saved if browser closes)

---

## 5️⃣ Order Placement & Orchestration


### Functionalities:

* Review cart before checkout
* Validate restaurant availability before checkout
* Confirm delivery address
* Place order
* Generate unique order ID
* Validate order details
* Update order status lifecycle:

  * Pending
  * Preparing
  * Out for Delivery
  * Delivered
* Handle order cancellations or disputes

---

## 6️⃣ Payment Processing

### Functionalities:

* Process online payments
* Validate payment credentials
* Secure transaction handling
* Handle payment success or failure
* Generate payment confirmation
* Handle refunds (if applicable)
* Calculate delivery fees dynamically based on distance

---

## 7️⃣ Delivery Management

### Functionalities:

* Receive confirmed order details
* Assign delivery personnel
* Track delivery status in real time
* Update delivery progress
* Confirm successful delivery

---

## 8️⃣ Notification System

### Functionalities:

* Send order confirmation notifications
* Notify users of order status changes
* Email or push notifications at each order stage
* Notify admin of cancellations or issues

---

## 9️⃣ Administrative Management (Admin Dashboard)

### Functionalities:

* View all orders (system-wide overview)
* Approve or reject orders
* Update order status manually if required
* Manage disputes and cancellations
* Coordinate with delivery service
* Monitor system operations (“God view” dashboard)
* Maintain platform stability and control

---

# 2. Logic Pseudocode

This pseudocode outlines the secure "Login" and "Registration" workflows, including credential validation and security checks.

#### **User Registration Logic**

```text
FUNCTION registerUser(email, password, name):
    IF database.findUserByEmail(email) EXISTS:
        RETURN error "User already exists"
    
    // Security: Never store plain text passwords
    hashedPassword = hashFunction(password, salt)
    
    newUser = create Object(
        email: email,
        password: hashedPassword,
        name: name,
        failedAttempts: 0,
        isLocked: false
    )
    
    database.save(newUser)
    RETURN success "Registration successful"
ENDFUNC

```

#### **Secure Login Logic**

```text
FUNCTION loginUser(email, plainPassword):
    user = database.findUserByEmail(email)
    
    IF user NOT FOUND:
        RETURN error "Invalid credentials"
        
    IF user.isLocked == TRUE:
        RETURN error "Account locked. Please reset password."

    IF verifyHash(plainPassword, user.password_hash):
        // Reset security counter on success
        user.failedAttempts = 0
        sessionToken = generateJWT(user.id)
        database.update(user)
        RETURN sessionToken
    ELSE:
        // Handle invalid attempts
        user.failedAttempts += 1
        IF user.failedAttempts >= 5:
            user.isLocked = TRUE
        database.update(user)
        RETURN error "Invalid credentials"
ENDFUNC

```
---

# 3. UML Diagrams



## FlowChart diagram
This diagram models:
- Login via Social SSO or Email/Password
- Success → session + dashboard
- Failure → attempts count + lockout after 5 tries

![FlowChart Diagram](docs/diagrams/Order_System/flow_chart/flow_chart.svg)

---

## Sequence diagram
The diagram shows three main user flows:

- Registration: The user submits registration details via the frontend, the backend checks if the email already exists, saves the encrypted credentials in the database, and sends a confirmation email.

- Login: The user logs in through the frontend, the backend retrieves the stored hashed password, verifies it, and returns a JWT/session token to grant access.

- Profile Update: The user updates their delivery address, the frontend sends the request with the token, the backend updates the user record in the database, and returns a success response.

![FlowChart Diagram](docs/diagrams/Order_System/sequence_diagram/sequence_diagram.svg)

---

## ERD diagram

This ERD models a user account system with support for multiple addresses and social logins.

User is the main entity, storing account details like email (unique), password hash, name, phone number, login security fields (failed attempts, lock status), and creation timestamp.

Address stores delivery/location information and links back to a user via user_id. A user can have multiple addresses, and one can be marked as the default.

SocialAccount stores linked social login accounts (e.g., Google, Apple) and connects to a user via user_id. A user can link multiple social accounts.

Relationships:

One User → many Addresses (manages)

One User → many SocialAccounts (links to)

![erd Diagram](docs/diagrams/Order_System/erd/erd.svg)