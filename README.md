# CS 499 – Software Engineering and Design Enhancement

## Project Overview

This project is an enhanced version of my Grazioso Salvare Rescue Animal System originally developed in IT 145. The application was written in Java and was designed to manage the intake, tracking, and reservation of rescue animals.

While the original application met its requirements, much of its functionality was handled within a single class. I wanted to improve the overall organization of the application, make the code easier to maintain, and introduce automated testing.

## Repository Organization

- **Original-IT145:** Contains the original application developed in IT 145.
- **Enhanced-CS499:** Contains the enhanced application developed for my CS 499 Computer Science Capstone.

## Enhancements

- Separated animal management and reservation functionality into dedicated service classes.
- Organized the code into application, model, service, and testing packages.
- Improved input validation, error handling, and menu navigation.
- Standardized input formats for animal information.
- Added reservation eligibility checks and duplicate record prevention.
- Implemented automated testing using JUnit 5.

## Software Engineering and Design

One of the primary goals of this enhancement was to improve the organization and maintainability of the original application.

By separating responsibilities into dedicated classes and packages, I was able to reduce the amount of functionality handled by the Driver class. This made the application easier to navigate, test, and modify without affecting unrelated functionality.

## Automated Testing

A suite of 27 automated tests was developed using JUnit 5 to verify application functionality, including:

- Animal intake and management
- Input validation
- Reservation eligibility
- Duplicate record prevention

All 27 tests passed during local testing.

## Technologies Used

- Java
- Eclipse IDE
- JUnit 5
- Git and GitHub

## Running the Application

Import the enhanced project into Eclipse and run Driver.java from the grazioso.app package.

To run the automated tests, execute AnimalSystemTest.java as a JUnit test.

## Course Outcomes

This enhancement demonstrates my ability to apply object-oriented design principles, improve the maintainability of existing software, and incorporate automated testing into the development process.

## Author

Michael Burch

Southern New Hampshire University

CS 499 – Computer Science Capstone
