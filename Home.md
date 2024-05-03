# **Project Name: NMSU Parking Lots**

**Team member names:** Desiree Gutierrez, Adam Warniment, Pauline Ros, Tyreke Hetzel

Our team consists of enthusiastic students skilled in various aspects of coding, all committed to the success of this project. Here's a brief overview of our expertise:

**Web Development:** Our developers are skilled in creating both the front-end user interfaces and the back-end functionalities of websites, ensuring they are effective and easy to use.

**Java and Other Languages:** We specialize in Java and are well-versed in several other programming languages, which helps us tackle a variety of challenges efficiently.

**Specialized Skills:** Team members also possess unique skills, from database management to algorithm development, covering all the technical bases needed for our project.

We aim to create a functional and innovative project. Dive into our wiki to discover more about what we’re building and the progress we're making. Use the links below to explore sections detailing our project's design, implementation, and updates.

# Welcome to the Parking wiki!

The product will influence the students of NMSU because the function is to look at the available parking spots for popular parking spots. This will be creating a function that will ask questions of the user and see if they are registered in this program so then do have to register each time for there permit, name and type of permit. This function will have a total of these variables: This function is first name, last name, student email without @nmsu.edu (So will could look for a person without duplicate of same first and last name), NMSU parking permit number, and type of permit (North residence, commuter, and faculty). If the user is already registered to the program then the program will look for user username in order to continue the program. This also makes the product functional so that the user doesn’t feel inconvenience about input all of the information for parking.

The next question for the program is going to be which parking lot that you want to park in. In this program there is only going to show which parking lots that are available to the user parking pass. So if the user is a commuter student it will only display commuter parking lots and all parking. If it is a residential user then only display all parking lots and residential parking lots. If it is a faculty user then only display all parking lots and faculty parking lots. 

Each of the parking lots will have a tree that will store arrays that are [Parking spot number, availability of spot (Probably represented as 0 or 1)]. This idea might change. Then there is going to a report function in the program that you could report for a wrong parking. 

The main purpose is to send the user to different functions that the user wants to use. The type of function that the program might use is Main, Register, Search, North Resident, Parking lot, remove, all Permit, commuter Permit, User and report.
 
If statement and else that asked if register to the program or not.
Yes then ask for a user username to search in the data structure for the ID. If found then look at the type of permit the user has to see which parking lot is available for use. Before asking the parking lot it will ask if “You want to park at NMSU or do you want to report an invalid parking.” Then it will go to the next section.
No, then the program will go in a long list of questions for the user to add into the data structure that should be the registration function. 
There is an if statement that will say if the user is currently registered in a parking lot then ask the user hour if they are currently still parking in the location. Else skip this part. 
Register purpose is to ask user questions then send the info into a data sheet or txt file. 

Ask users if they have a parking permit in the nmsu else exit program  and print out “there is a free parking lot in NMSU near the pan american center. Thank for your time” Asking User “firstName, lastName, username, permit number, permit type”
Send this array into the text file or data sheet.
Search purpose is the search for username to see if it is registered then send back the user permit type.

The parking lot purpose is to look at available parking spots and tell which user which are available then user chose spot. The system changes the spot from available to not available.

Report purpose is to report parking wrong. Report the function of problem parking. Asking user what about car type, make, model, and location.

The primary end users of the NMSU Parking Lots project are NMSU students, faculty, and staff members who require efficient access to campus parking. These users possess varying levels of technical proficiency, but all share a need for streamlined parking management solutions. While capable of providing personal information for registration, users may encounter difficulties with complex processes. Therefore, the system prioritizes simplicity and clear navigation to minimize user errors. End users must be able to easily navigate the system to check parking availability, select preferred lots, and report incorrect parking instances. Understanding potential user frustrations is crucial to designing a user-friendly product that effectively meets their needs.

The NMSU Parking project aims to streamline parking processes at NMSU, enhancing convenience for students, faculty, and staff. Its core functionality includes user-friendly registration, real-time parking availability updates, and a reporting system for incorrect parking instances. The product's value proposition lies in its ability to save time and reduce frustration associated with campus parking. The minimum viable product (V1.0) will prioritize these essential features, ensuring immediate benefits for users while setting the stage for future enhancements.



