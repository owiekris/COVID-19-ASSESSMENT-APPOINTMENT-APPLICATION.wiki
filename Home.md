Welcome to the COVID-19-ASSESSMENT-APPOINTMENT-APPLICATION wiki!
This wiki is the main source of documentation for the users and developers of the software. Please read the [README file]() which provides a brief description of the application and the instructions to build, test, and execute the application.

## Table of Contents
* [Project Description](https://github.com/owiekris/COVID-19-ASSESSMENT-APPOINTMENT-APPLICATION/wiki#project-description)
* [Software Requirements](https://github.com/owiekris/COVID-19-ASSESSMENT-APPOINTMENT-APPLICATION/wiki#software-requirements)
* [Software Design](https://github.com/owiekris/COVID-19-ASSESSMENT-APPOINTMENT-APPLICATION/wiki#software-design)
* [Documentation](https://github.com/owiekris/COVID-19-ASSESSMENT-APPOINTMENT-APPLICATION/wiki#documentation)


### Software Design

As the title of the project entails, the program is designed to allow users to perform COVID-19 self-assessment as well as book appointments at timeslots of their liking. To accomplish this, the user will need to provide various inputs to the program, which in turn fulfills various conditions and triggers functions within the program. A flowchart explaining the program’s logic and model can be found in Appendix A. 

Once the program starts, the user is asked if they are a new or returning user. The program will accept 0 for old and 1 for new users. If the user specified that they are a new user, the program will take them to the New User interface. Here, the user will be asked to enter their First & last name, Postal Code, e-mail address, and their Health Card Number. If the user specified that they are old, the program will ask for their Health Card number to check if they are in fact already registered in the program’s database. The program will then perform a simple search for the entered Health Card number in the CSV file where all data is stored and return an error message if not found. If the health card number is not found, an error message will be displayed, and the user will be directed to the New User interface.  

Now the user will be able to access the program’s main interface, which includes 4 options: Book a vaccination appointment, COVID-19 self-screening, manage your appointments, and exit the program. The user will be required to enter a number from 1-4 accordingly.  

If the user selects option 1, they will be taken to the vaccine booking interface. Here, the program will display the earliest available appointment slot, and ask the user if they’d like to choose another date. The program will take inputs of 0 and 1 for no and yes, respectively. If the user responds with yes, the user will be prompted with the available dates and asked to select a date. Selecting a date will reveal the timeslots available for that date.  

If the user selects option 2, they will be directed for self-screening. In this screen, the user will be prompted with a set of COVID-19 screening questions used by Health Canada and Government of Ontario to determine if the user is symptomatic. The determination will be made based on the guidelines provided by Health Canada. If the user is found to be symptomatic, the program will recommend the user to self-isolate and see their healthcare provider and return in 2 weeks to book an appointment. The user will then be taken back to the main interface of the program. 

If the user selects option 3, they will be taken to the appointment management section. Here, the user can view their current appointment, and choose to setup a new appointment. The program will first check if the user has an appointment, and if they do not, they will be taken to the appointment booking section. This part of the program will work similarly to option 1, where the earliest date is displayed and if the user wants to select a new date, they will be prompted with the available dates & asked to select one. 

If the user selects option 4, the program will cease running and close. 

The final part of the program prompts a confirmation to the user on-screen once they have booked an appointment. It will also print a .txt file and send an e-mail as receipts. The program will then cease running & close. Please note that the program will store all information entered by the user in a .csv or .txt file. 
