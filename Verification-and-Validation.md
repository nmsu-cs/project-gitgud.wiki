# Verification and Validation

This page details the processes and outcomes related to the verification and validation of the NMSU Parking Lots system, ensuring that the software meets its intended functionalities and user requirements effectively.

## Verification

### Overview
Verification of the NMSU Parking Lots system involved a rigorous testing regimen to ensure the software operates correctly under various scenarios and use cases.

### Testing Methods
- **Manual Testing**: Initially, our team conducted extensive manual testing, attempting to break the program with incorrect inputs, repetitive tasks, and lengthy inputs. This phase focused on identifying bugs in the back-end processes.
- **Automatic Testing**: As development progressed, we implemented automated tests using JUnit Jupiter to efficiently test individual components. This approach helped us identify and resolve a significant number of bugs quickly.

### Outcomes
Through combined manual and automated testing, we significantly enhanced the software's stability and functionality, rectifying issues that could impact user experience and system reliability.

## Validation

### Overview
Validation was conducted to ensure that the system behaves as expected from an end-user perspective and that all functionalities are implemented correctly.

### Validation Process
- **User Simulation**: We simulated basic user interactions with the app to validate the functional accuracy. Each functionality, such as reserving a parking spot or reporting a violation, was tested from a user's viewpoint.
- **Functionality Checks**: For each intended functionality:
  - **Parking Reservation**: Confirmed that when a user selects a parking spot, the system accurately allocates the spot to them and provides appropriate feedback.
  - **Violation Reporting**: Tested the system's ability to handle reports of parking violations effectively.
  - **Parking Search**: Ensured that the search feature returns correct and timely results based on user permissions and requests.

### Results
The validation tests confirmed that all system functionalities are executed as per the specifications. The system successfully met the requirements for different user roles, including students, faculty, and visitors, across various scenarios.

### User Role Testing
- **Comprehensive Role Testing**: We tested the system's response across different user roles to ensure that each user experience is consistent with the system's design. This included:
  - **Students**: Verifying student-specific functionalities like searching for student-designated parking spots.
  - **Faculty**: Ensuring faculty members have access to their reserved areas and functionalities.
  - **Visitors**: Confirming visitor access to appropriate parking areas without encumbrances.

## Conclusion

The rigorous verification and validation processes have ensured that the NMSU Parking Lots system is robust, reliable, and ready for deployment. The system meets the specified requirements and is expected to enhance the parking experience for all users at NMSU, delivering a product that not only meets but exceeds expectations.
