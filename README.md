# Airline Database Design

## Overview

This project is a relational database system designed to manage airline operations including flights, passengers, and orders.  
The focus of the project is database design, SQL development, and implementation of business logic at the database layer.

---

## Database Structure

The system includes the following main entities:

- Flights – flight scheduling and pricing information
- Orders – passenger bookings for flights
- Passengers – customer information
- Lines – flight routes and operational data

Relationships between entities are implemented using primary and foreign keys to ensure data integrity.

---

## SQL Objects

The project includes advanced SQL components:

### Views
- Data aggregation and unified representation of flights, passengers, and orders
- Weekly flight filtering view
- Views for analyzing most and least active flight lines

### Stored Procedures
- Update flight pricing with business rules
- Cancel flight orders

### Functions
- Scalar function to calculate the most profitable passenger
- Table-valued function for analyzing flight frequency

### Triggers
- Automatic pricing adjustment for night flights
- Business logic enforcement on data insertion

---

## Key Concepts

- Relational database design
- Data normalization and relationships
- Business logic implementation in SQL
- Aggregation and analytical queries
- Window functions and ranking
- Performance considerations in SQL design

---

## Notes

The system demonstrates practical SQL development with a focus on:
- Data consistency
- Business rule enforcement
- Analytical query design

Known areas for improvement:
- Replace cursor-based logic with set-based operations
- Improve indexing strategy for large-scale data
- Reduce dependency between views and functions
- Optimize performance for high-volume data scenarios

