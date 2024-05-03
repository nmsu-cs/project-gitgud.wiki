# Software Design

This page outlines the software design of the NMSUEZPARKING system. It includes a UML class diagram of our current and intended software architecture and a detailed description of the classes and their responsibilities. Understanding these components will help new developers get up to speed and contribute effectively.

## UML Class Diagrams

Here are the UML class diagrams that illustrate the actual classes in our code, including both implemented and planned classes, showing their relationships such as inheritance, aggregation/composition, and associations.

### Current Class Diagram
![Current Class Diagram](https://github.com/nmsu-cs/project-gitgud/assets/157758680/aec5def6-4802-4038-a968-2d3c00224569)

### Planned Class Diagram
![Planned Class Diagram](https://github.com/nmsu-cs/project-gitgud/assets/111619604/b46d82f0-63c5-49a4-9e6e-5596912ed320)

## UML Explanation

The parking system is structured into several major classes, each with specific responsibilities critical to the system’s functionality.

### 1. Parking Lot Class
- **Responsibilities**:
  - Manages the details of parking lots including total capacity, current occupancy, and availability status.
  - Handles tasks such as creating parking lots, displaying available spots, managing user entry and exit, and updating statuses in text files.
- **Multiplicity**:
  - Not a singleton class; multiple instances represent various parking lots.

### 2. User Class
- **Responsibilities**:
  - Stores and manages user information, such as their Aggie ID.
  - Facilitates user interactions with the parking system.

### 3. Search Class
- **Responsibilities**:
  - Processes user requests to search for available parking spots across different lots.
  - Displays parking options and reads lot information from persistent storage to show current availability.

### 4. Remove Parking Lot Class
- **Responsibilities**:
  - Manages the removal of vehicles from parking spots.
  - Updates parking lot statuses to reflect changes.

## System Design and Control

- **Modularity**:
  - The system adopts a modular design, with each class dedicated to handling specific aspects of the parking management process.
- **Control Flow**:
  - User interactions drive the system, guiding actions such as searching for parking and removing vehicles.
- **External Communication**:
  - Involves reading from and writing to text files to manage parking lot data.
- **Threading**:
  - Currently, the system operates without multi-threading, handling tasks in a sequential manner.

## Contributions and Maintenance

- **Encapsulation and Modularity**:
  - Classes adhere strictly to encapsulation and modularity principles, simplifying maintenance and future extensions.
- **Developer Onboarding**:
  - New developers should familiarize themselves with the class responsibilities and interactions detailed above to effectively contribute to the project.

This documentation provides a comprehensive overview designed to equip new team members with the knowledge needed to understand and contribute to the NMSUEZPARKING system.
