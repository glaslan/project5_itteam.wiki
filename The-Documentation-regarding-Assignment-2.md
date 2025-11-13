## An overall description of the organization as it stands currently.

Extraordinary Adventure Club Emporium Enterprise Software is a System of Modules that attends to the needs of the EACE Restaurant-Animatronic Entertainment Company. As it pertains to the daily operations of such a business. The Overall Enterprise System consists of a Series of eight parts or Modules. At the Top of the Modules is the server-side IT, which manages the server's operations and provides assistance where possible. Next is the Database, which holds all the Information for the Modules to call as needed. From there is you have the remaining six modules. Transactions, which manage the financial aspect of the Software, ensure that all records of money going in and out of the company are accurately tracked. Then there’s the HR Module, which, as it stands, manages the employee side of things, from credentials to complaints. All the backend employees and managers pass through them. The Point of Sale Module connects to handle the tracking and management of customer sales, sending that information to Transactions. It is the front-end facing side, where customers can buy whatever they wish (As long as it's sold). But how do Customers choose their meals and what they wish to purchase? That is handled by the Menu team, which handles the restaurant's menu and UI to display it to the customers, as well as making changes to the menu as items are added or removed. Don’t leave out Facilities; they have a very important module too. They manage maintenance for the entire club, from washrooms and the arcade to the mascots of the Club itself, the Animatronics, handling all maintenance requests. Finally, the Inventory Management Module Team, which handles tracking, ordering and management of the restaurant's entire inventory, from prices to ingredients for the food! All of these modules come together from the Enterprise Software, with each module being integrated into the server through webhooks, much like a fishing line, pulling them in and allowing them to communicate with each other after testing, of course. Each Part of the machine communicates and works with each other to create a picture of an enterprise system that is currently working together to properly run. Below is a helpful Diagram for understanding how these parts interact! 





## A description of the IT component as it stands currently.
The Server currently uses Jenkins to host the webhooks, which will pull the team's containers to the server and allow them to be integrated into the server. The Database already has access with the proper permissions to perform its necessary tasks without being able to modify server settings. IT Team manages and helps other teams as we work to get the server ready to pull in the other teams containers through the pipeline and into the System.

## A description of the Transactions Team component as it stands currently.
They provide a route to record transactions and view them. As work is underway to create a budget, if the teams attempt to purchase items over budget, they will not be allowed to do so. Currently, all aspects related to the database are in pseudo-code until they can set up database integration.

## A combined list of requirements across your two teams.
**Transactions Requirements:**
-	Create Logs of Any Transactions within the System.
-	Update those logs in the Database.
-	Generating Reports of the Logs Recorded.
-	Create a Budget so that if a Team tries to make a transaction that goes over budget, it gets denied.

**IT Team Requirements:**
-	Create Webhooks to pull the containers used by the other teams.
-	Use Jenkins to manage the Webhooks.
-	Integrate the different modules into the Server as they are pulled.
-	Manage Connections to the Server by using select ports.

## Recommendations for appropriate conditions of making a change to the requirements.
Generally, the Best recommended option is to allow the Transactions team to do what it needs too, only time a change regarding server-side management should be changed when it comes to requirements is if there is a problem with how the module is being pulled into the server or communication between the modules as managed by the server.

## Relevant tests for ensuring the effective running of the enterprise (as it pertains to the two groups involved.)
Due to the nature of the IT Team and its interactions with the teams' environments, especially as it pertains to the Transactions Team.  There aren’t many tests that can be conducted to ensure the effective operation of the Enterprise. However only two that I can think of are as follows.

1.	Test the Communication between the server and the module once it's pulled into the server. This would allow for understanding whether the modules are pulling properly and the server is doing its job, which in turn allows communication between the module and the Database as needed. 
2.	Test the Webhooks to ensure that the other teams' modules are being pulled and integrated into the Server as well as the Enterprise System as a whole, which is run through the Server.
