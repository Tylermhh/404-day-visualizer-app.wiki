This is the UML Class diagram that represents the data model for Taskcraft.

![unnamed](https://github.com/Tylermhh/404-day-visualizer-app/assets/47995302/737394f7-5508-41ea-9462-ea6bd5bb813f)

Last Updated: 2/22/2024

* Users are identified using an ID. They hold information regarding the User's username and password. Each user has their own list of categories. 

* Tasks are identified using a TaskID. Each Task is owned by a specific User, as specified by the UserID. Each Task contains information about the task name, description, which category it belongs to, its priority, the desired start date, the end date, the deadline, and whether or not the task is done or not. 

* Categories hold information regarding their name and what color they may be. The colors are stored in hex values. 

Users have a one to many relationship with Tasks and a one to many relationship with Categories. 
Tasks have a many to one relationship with Categories. 