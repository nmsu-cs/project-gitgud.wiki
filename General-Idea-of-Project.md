# General Idea of Project

## Overview

The project aims to enhance the parking experience at NMSU by developing a system that efficiently manages parking availability and user registration. The system is designed to simplify the process of finding and securing parking spots, particularly in high-demand areas, and to ensure that users have a seamless interaction with the parking management system.

## Key Features

### User Registration and Management
- **Functionality**: Automates the user registration process to avoid repetitive data entry on each visit. Users will register with their first name, last name, student email (excluding `@nmsu.edu`), NMSU parking permit number, and type of permit.
- **Data Handling**: Uses a structured approach to manage duplicate names and other user details through a system that checks for existing registrations before proceeding.

### Parking Availability Query
- **Functionality**: Allows users to query which parking lots are available based on their permit type.
- **User Specific Display**: For commuter students, the system displays only commuter and all-access parking lots. Residential users see residential and all-access lots.

### Parking Data Structure
- **Storage Mechanism**: Utilizes a tree data structure to store parking lot information, which might include arrays of parking spot numbers and their availability.
- **Alternative Approach**: Considers using a double array for managing parking data.

### Reporting System
- **Functionality**: Includes a feature for users to report incorrect parking, enhancing enforcement and compliance.

## Functional Breakdown

### Program Functions
- **Total Functions**: The system comprises approximately 9 functions including Main, Register, Search, Report, and specific parking lot functions like O’donald, Horseshoe, etc.
- **Conditional Logic**: Utilizes if-else statements to navigate through user registration, parking lot selection, and reporting features based on user inputs and registration status.

### Registration Process
- **Detailed Queries**: Asks users a series of questions to gather necessary information if they are not already registered.
- **Data Storage**: Information collected is stored in a structured data sheet or text file for future reference.

### Parking Management
- **Spot Selection**: Allows users to select parking spots which are then updated from available to not available in the system.
- **Capacity**: Designed to support a minimum of 1000 users.

## Sprint Overview

### Development Sprints
- **Sprint 1: Data Structure Setup** - Implement and test data structures for managing parking data.
- **Sprint 2: Parking Sections Integration** - Integrate and test all parking sections within the system.
- **Sprint 3: Permit Validation and Parking Allocation** - Implement permit validation and ensure correct parking allocation based on permit type.
- **Sprint 4: Time-based Parking Restrictions** - Develop and test time-based parking management features.
- **Sprint 5: Testing and Refinement** - Conduct thorough testing, debug issues, and refine the system for optimal performance.

## Conclusion

This project aims to significantly improve the parking experience at NMSU by leveraging advanced data structures and user-friendly interfaces to manage parking availability and user interactions effectively.
