
![NMSUEZPARKING](https://github.com/nmsu-cs/project-gitgud/assets/157758680/aec5def6-4802-4038-a968-2d3c00224569)



![Untitled 2](https://github.com/nmsu-cs/project-gitgud/assets/111619604/b46d82f0-63c5-49a4-9e6e-5596912ed320)



UML Explanation
The parking system consists of several major classes that are responsible for different aspects of the projects’ functionality. 
1.	Parking Lot Class:
	This class manages the parking lots, including their total capacity, current occupancy, and availability status.
	Responsibilities include creating parking lots, displaying available spots, handling user entry and exit, and updating parking lot         status in text files.
	It is not a singleton class since multiple parking lots can exist simultaneously.
2.	User Class:
	Represents individual users of the parking system.
	Responsibilities include storing user information such as their Aggie ID and managing user interactions with the system.
3.	Search Class:
	Handles user requests to search for available parking spots in different parking lots.
	Responsibilities include displaying a menu of parking lots, reading parking lot information from files, and displaying available spots.
4.	Remove ParkingLot Class:
	Deals with removing parked vehicles from parking lots.
	Responsibilities include providing methods to remove vehicles from specific parking lots and updating the parking lot status                  accordingly.

The system adopts a modular design approach, where each class focuses on a distinct aspect of the functionality. Through their interactions, these classes collectively deliver a seamless user experience. Control in the system revolves around user interaction, driving actions like searching for parking spots and removing vehicles. Threading isn't utilized in this iteration; the system operates sequentially, responding to user commands. External communication involves file handling for storing and retrieving parking lot information. The system reads parking lot status from text files, updating them as needed based on user actions. The classes adhere to encapsulation and modularity principles, facilitating easier maintenance and future extension. Understanding these classes' responsibilities and interactions would be crucial for contributing to further development if joining the project at this stage.




