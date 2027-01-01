# Dhara: Water Tanker Booking and Delivery Management System

Coursework project for CS5003NI Data Structures and Specialist Programming.

Dhara is a planned Java Swing desktop application for a small water tanker business. Customers will book tankers, and an administrator will manage bookings, tankers and deliveries.

## Status

Planning stage. This repository holds the wireframes. The Java code has not been added yet.

## Planned features

- Customer and administrator login
- Add, view, edit and delete bookings, with input validation
- A daily delivery queue, served first come, first served
- Restore the last deleted booking
- Search and sort bookings
- Admin dashboard with totals, recent bookings and weekly income
- Delivery history with export to a text file

## Planned data structures and algorithms

| Structure or algorithm | Use |
| --- | --- |
| ArrayList | Current bookings |
| Queue | Today's pending deliveries and the five newest bookings |
| Stack | Deleted bookings |
| LinkedList | Delivery history |
| Binary search | Booking ID or date |
| Linear search | Part of a customer name or area |

## Planned technology

Java, Swing (JFrame), Apache Ant and Apache NetBeans, using the Model-View-Controller pattern.

## Wireframes

The editable file is [dhara-wireframes.drawio](docs/wireframes/dhara-wireframes.drawio). Open it at [app.diagrams.net](https://app.diagrams.net).

![Screen map](docs/wireframes/00-screen-map.png)
