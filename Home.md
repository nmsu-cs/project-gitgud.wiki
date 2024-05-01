Project Name: NMSU Parking Lots

Team member names: Desiree Gutierrez, Adam, Pauline Ros, Tyreke Hetzel

Welcome to the Parking wiki!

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
