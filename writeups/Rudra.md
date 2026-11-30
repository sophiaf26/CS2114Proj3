## 1. What changed from the spec, and why?

One of our biggest changes was adding multiple baristas so that multiple orders could be worked on at the same time instead of only having one order in progress. 
We also added a predefined drink menu with different preparation times to make the system more realistic.

## 2. What does "separation of concerns" mean to you after this project?

I learned that separation of concerns means giving each class its own responsibility instead of having one class handle everything. 
In BrewQueue, the model handles the order logic, the view handles user interaction, and the controller connects the two.

## 3. Where did keeping the model and view apart pay off?

It helped when we started adding more features because we could change the order logic without having to completely change the view. 
It also made testing easier because we could test the model without needing to interact with the console.

## 4. What did adding your D4 feature reveal about your design — and what would you draw differently if you started over?

Adding multiple baristas showed that our original design needed to account for multiple orders being in progress at once and keeping track of available baristas. 
If I started over, I would plan for multiple baristas from the beginning instead of having to expand the original queue design later.

## 5. Where did MVC feel like overhead, and how did you handle it?

MVC sometimes felt like extra work because adding one feature could require changes across multiple classes. 
We handled this by keeping each class responsible for its own part of the program instead of putting all the logic in one place.

## 6. How did your approach to using GenAI shift across all three projects?

At first, we mainly used GenAI to help find mistakes, clean up code, and explain things we didn't understand. 
As the projects became more complicated, we started using it to help develop difficult logic, like the multiple baristas feature, while still reviewing and testing the code ourselves.
