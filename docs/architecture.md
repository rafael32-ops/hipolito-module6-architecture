# Food Ordering System Architecture

## 1. System Overview

The Food Ordering System is a web-based application that allows customers to browse available food items, place orders online, and monitor the status of their orders. It helps restaurants manage customer orders efficiently while providing a faster and more convenient ordering experience.

---

## 2. Problem Statement

Many restaurants still use manual ordering methods, which can result in incorrect orders, long waiting times, and inefficient order management. This system aims to improve the ordering process by allowing customers to order online while helping staff manage orders digitally.

---

## 3. Three-Tier Architecture

The system follows a three-tier client-server architecture:

- Presentation Layer
- Application Layer
- Data Layer

---

## 4. Presentation Layer

*Technology:* Vue.js

Responsibilities:

- Display menu items
- Accept customer orders
- Show order status
- Display order confirmation

---

## 5. Application Layer

*Technology:* Node.js + Express

Responsibilities:

- Receive user requests
- Validate customer input
- Process orders
- Compute total amount
- Update order status
- Communicate with the database

---

## 6. Data Layer

*Technology:* MongoDB Atlas

Responsibilities:

- Store customer information
- Store menu items
- Store order details
- Store payment information
- Retrieve requested data

---

## 7. Component Responsibilities

| Component | Responsibility |
|------------|----------------|
| Customer | Places food orders |
| Vue.js | User Interface |
| Node.js + Express | Business Logic |
| MongoDB Atlas | Data Storage |

---

## 8. Architecture Diagram

mermaid
flowchart TD

subgraph Presentation_Layer
    A[Customer]
    B[Vue.js Frontend]
end

subgraph Application_Layer
    C[Node.js + Express Backend]
    C1[Authentication]
    C2[Order Processing]
    C3[Menu Management]
end

subgraph Data_Layer
    D[(MongoDB Atlas)]
    D1[Users]
    D2[Menu]
    D3[Orders]
end

A -->|Browse Menu / Order Food| B
B -->|HTTP Request| C

C --> C1
C --> C2
C --> C3

C1 --> D1
C2 --> D3
C3 --> D2

D1 --> C1
D2 --> C3
D3 --> C2

C -->|JSON Response| B
B -->|Display Result| A

---

## 9. Data Flow

1. Customer opens the website.
2. Customer browses the menu.
3. Customer places an order.
4. Vue.js sends the request to Node.js.
5. Node.js validates the request.
6. Node.js stores the order in MongoDB.
7. MongoDB returns the result.
8. Node.js sends the response to Vue.js.
9. Vue.js displays the confirmation to the customer.

---

## 10. Proposed Database Plan

### Database Name

food_ordering_db

### Collections

- users
- menu
- orders

### Orders Collection

| Field | Type |
|------|------|
| _id | ObjectId |
| customerName | String |
| items | Array |
| totalPrice | Number |
| orderStatus | String |
| orderDate | Date |

---

## 11. Architectural Design Justification

The three-tier client-server architecture separates the user interface, application logic, and database into independent layers. This design improves maintainability, scalability, security, and simplifies future system enhancements.

---

## 12. Architectural Limitations

This project only presents the architectural design. The actual implementation, authentication, payment gateway, deployment, and security features will be developed in future modules.