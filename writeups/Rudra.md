# BrewQueue

## 1. How to Compile and Run

### Running the Program
1. Open the BrewQueue project in Eclipse.
2. Make sure all required libraries are included in the project.
3. Locate the class containing the BrewQueueController.
4. Right-click the class and select **Run As → Java Application**.
5. Follow the console instructions to add orders, start orders, complete orders, and manage the baristas.

## 2. Running the Tests

1. Open the BrewQueue project in Eclipse.
2. Navigate to the test classes.
3. Right-click an individual test class.
4. Select **Run As → JUnit Test**.
5. Review the results in the JUnit window to see whether the tests passed.

## 3. GenAI Usage Since D4

Since D4, we used GenAI to help us work through more complicated programming problems, especially when implementing the multiple baristas feature. We used it to understand how the new functionality would affect multiple classes, including the model, controller, and view. GenAI helped us develop an approach to assigning waiting orders to available baristas and managing multiple orders at once. However, we still had to review the suggestions, make adjustments to fit our existing code, and test the implementation to make sure everything worked correctly.

## 5. Class and Test File Attribution

The following table lists each class and test file along with the group member responsible for contributing to it.

## Class and Test File Attribution

| Class / Test File | Contributor(s) | Contribution |
|---|---|---|
| BrewQueueController.java | Rudra Dutta | Implemented controller logic and communication between the model and view. |
| BrewQueueControllerTest.java | Rudra Dutta | Created tests for controller functionality and interactions with the model and view. |
| BrewQueueModel.java | Will Fleming | Implemented the main order management logic, including waiting, in-progress, and completed orders. |
| BrewQueueModelTest.java | Will Fleming | Tested model functionality, including order creation, queue management, and order completion. |
| BrewQueueView.java | Sophia Fussman | Implemented the console interface, menus, and user interaction. |
| BrewQueueViewTest.java | Sophia Fussman | Tested view functionality and console interactions. |
| LinkedQueue.java | Rudra Dutta | Implemented the linked queue data structure used to manage waiting orders. |
| LinkedQueueTest.java | Rudra Dutta | Created tests for queue operations, including adding, removing, and accessing elements. |
| Node.java | Andersson Galvez | Implemented the generic node structure used by the linked queue. |
| NodeTest.java | Andersson Galvez | Tested node functionality and its data and link operations. |
| Order.java | Andersson Galvez | Implemented the Order class to store customer, drink, preparation, and order status information. |
| OrderTest.java | Andersson Galvez | Tested order functionality, including order information and status changes. |

