# Food Ordering System

## Student Information

- *Name:* Rafael Joshua
- *Course:* BSCS
- *Subject:* Software Engineering 1
- *Module:* Module 6 - Architectural Design

---

## Project Overview

The Food Ordering System is a web-based application that allows customers to browse food menus, place orders, and track their orders online. It helps restaurants manage customer orders efficiently and provides a faster and more convenient ordering experience.

---

## Problem Statement

Many small restaurants still use manual ordering, which can result in long waiting times, incorrect orders, and difficulty managing customer requests. The proposed Food Ordering System aims to improve the ordering process by making it faster, more accurate, and easier to manage.

---

## Target Users

- Customers
- Restaurant Staff
- Administrator

---

## Main Features

- Browse Food Menu
- Place Food Orders
- Track Order Status
- Manage Menu Items
- View Order History

---

## Technology Stack

- *Frontend:* Vue.js
- *Backend:* Node.js + Express
- *Database:* MongoDB Atlas
- *Version Control:* Git & GitHub

---

## Repository Structure

text
surname-module6-architecture/
├── README.md
└── docs/
    └── architecture.md

---

## System Architecture

mermaid
flowchart LR

A[Customer]
B[Vue.js Frontend]
C[Node.js + Express Backend]
D[(MongoDB Atlas)]

A -->|Browse Menu / Place Order| B
B -->|HTTP Request| C
C -->|Read & Write Data| D
D -->|Order/Menu Data| C
C -->|JSON Response| B
B -->|Display Result| A

---

## Project Status

This project is currently in the architectural design phase. The actual application will be developed in future modules.