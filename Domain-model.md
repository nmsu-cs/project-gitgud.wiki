# **Domain Model**
## Overview
The domain model provided below offers a visual representation of the main entities within our parking management system and their interactions. This model is crucial for understanding the relationships and data flow between different parts of the system, which is essential for both development and troubleshooting. By mapping out these entities and their connections, we can better design and implement a system that meets the needs of NMSU's diverse parking stakeholders.

## Diagram
![Domain model](https://github.com/nmsu-cs/project-gitgud/assets/157758680/e11e22ac-ac1b-4781-80cb-f7b81d6bbc85)

## Entities Description
### User
- **Attributes**:
  - `UserName`: The username of the account holder.
  - `AggieID`: A unique identifier for students and faculty at NMSU.
- **Operations**:
  - `UserChange()`: Allows the user to update their account information.
- **Description**: Represents both students and faculty members who use the system to find parking spots and manage their parking accounts.

### Main
- **Attributes**:
  - `HashMap User Information`: Stores user information in a key-value pair where the key is the user ID and the value is the user data.
- **Operations**:
  - `GetUserInformation()`: Retrieves user data from the system.
  - `SendUserDifferentUser()`: Allows communication or data transfer between different user types.
  - `OpenPage()`: Opens different pages within the application based on user interaction.
- **Description**: Acts as the central processing unit of the system, managing user sessions and interactions within the application.

### Parking Lots
- **Operations**:
  - `ChangeParkingLot()`: Modifies the details of a parking lot.
  - `RemoveParking()`: Removes a parking spot from the system.
  - `AddParking()`: Adds a new parking spot to the system.
  - `SearchParking()`: Searches for available parking based on criteria.
  - `DisplayParkingLot()`: Shows available parking lot information to the user.
- **Description**: Manages all data and actions related to the parking lots on campus, from maintaining records of available spots to updating status in real-time.

### Report
- **Operations**:
  - `SendReport()`: Allows users to send reports, likely about parking violations or issues.
- **Description**: Used by both parking enforcement officers and users to report parking incidents, contributing to the system's enforcement and compliance capabilities.

## Relationships and Data Flow

- **User to Main**: Users interact with the `Main` entity to access and manipulate their personal and parking data.
- **Main to Parking Lots**: The `Main` entity directs user commands to the `Parking Lots` entity, handling the logic for searching and managing parking spaces.
- **Parking Lots to Report**: Activities in the parking lots can trigger reports, either automatically or through user input, which are managed by the `Report` entity.

This domain model forms the foundational structure upon which our parking management system is built, ensuring a robust, user-friendly interface that effectively meets the diverse needs of NMSU's campus community.