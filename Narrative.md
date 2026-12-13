
# Software Engineering and Design Enhancement

## Grazioso Salvare Rescue Animal System

### Artifact

For the first enhancement, I selected the Grazioso Salvare Rescue Animal System that I originally developed in IT-145. The application was written in Java and designed to manage rescue dogs and monkeys, including their information, training status, availability, and reservations. This was one of my earlier experiences working with OOP, inheritance, and multiple classes within the same application.

### Justification

This project was chosen because it gives me an opportunity to demonstrate how my skills have developed since I first started working with Java. While the original application met the requirements of the original assignment, there was room for improvement. Most of the functionality was contained within the Driver class, which handled user interaction, animal intake, reservations, and displaying records. Although this approach worked for a smaller application, it makes the code harder to maintain and expand.

I believe the biggest improvement I made was separating these responsibilities into different classes. I created an AnimalService class to manage animal records, searching, and duplicate prevention, along with a ReservationService class to handle reservation eligibility and updates. This allowed the Driver class to focus on the menu and user interaction. I also organized the project into separate packages for the application, animal models, services, and testing. These changes made the overall structure easier to follow and gave each part of the program a clearer purpose.

I also improved how the application handles user input. The original program had limited validation, so I added checks for the required fields, numerical values, dates, and other information entered during animal intake. I introduced numbered selections for certain fields and reservations to reduce input errors. The application now provides clearer feedback when invalid information is entered rather than simply accepting it or risking an error. I also improved how animal information is displayed, including age and measurement units, and added an option to return to the main menu after reviewing animal records.

Another addition was automated testing. I created a JUnit 5 test class containing 27 tests covering animal records, duplicate prevention, reservation eligibility, input validation and formatting. This helped verify that the different components behaved as expected and that the changes I made did not interfere with the application’s existing functionality.

### Course Outcomes

I believe this enhancement met the goals I outlined in Module One, especially outcomes three and four. By restructuring the application, I demonstrated the ability to evaluate an existing design, improve the functionality, and apply SWE principles such as modular programming, inheritance, and automated testing. I also made progress toward outcome five by improving input validation and reducing the risk of invalid or inconsistent data. I don’t believe any changes to my original outcome coverage plan are necessary.

### Reflection

I learned how different a project can look when revisiting with more experience When I originally completed this project, my focus was primarily on getting the application to meet the requirements. This time, I was thinking more about how the code was organized, whether responsibilities were separated appropriately, and how easily someone could make changes to it later.

One challenge was restructuring the application without breaking the functionality that was already there. Moving animal management and reservations into separate service classes required me to reconsider how the different parts of the program interacted. I also encountered issues while improving the input validation and testing, when working with private methods and reflection in JUnit.

I also spent time improving the organization of the project by separating the Java classes into packages and moving the JUnit tests into their own source folder. This was something I had not originally included in my enhancement plan, but it made sense as I worked toward a more maintainable design. This drives home the fact that software development takes more than just writing code that produces the expected output. It also involves making decisions about structure, readability, testing, and future maintenance.
