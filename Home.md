Welcome to the COVID-19-ASSESSMENT-APPOINTMENT-APPLICATION wiki!
This wiki is the main source of documentation for the users and developers of the software. Please read the [README file]() which provides a brief description of the application and the instructions to build, test, and execute the application.

# Table of Contents
* [Project Description](https://github.com/owiekris/COVID-19-ASSESSMENT-APPOINTMENT-APPLICATION/wiki#project-description)
* [Software Requirements](https://github.com/owiekris/COVID-19-ASSESSMENT-APPOINTMENT-APPLICATION/wiki#software-requirements)
* [Software Design](https://github.com/owiekris/COVID-19-ASSESSMENT-APPOINTMENT-APPLICATION/wiki#software-design)
* [Documentation](https://github.com/owiekris/COVID-19-ASSESSMENT-APPOINTMENT-APPLICATION/wiki#documentation)

## Project Description
COVID-19 has dramatically changed people’s lives and caused major shift in the health sector, from digitization of healthcare to advancements in medicine. Various healthcare apps have been deployed in response to COVID-19 to reduce exposure, monitor symptoms, spread awareness, etc. In addition, various communication & media techniques have been utilized to relay information to the public. Terms such as “flatten the curve” became a particularly useful way to spread awareness to vast audiences and encourage vaccination over a brief time using social media and television networks [1]. Similarly, COVID-19 screening, assessment, and booking tools have made healthcare access easier. However, most tools are secluded from each other or developed in silos, which can cause confusion and accessibility issues for users lacking computer experience. Thus, our group’s goal is to centralize these three aspects of COVID-19 digitization - Screening, Assessment, & Appointment - to provide a one-stop-shop with good user experience, reliability, and fast response.  

There have already been a few challenges in these COVID-19 tools - for example, in the US, the Vaccine Administration Management System (VAMS) directed clinic administrators to patient portal instead of the administrators’ portal, and sometimes did not allow patients to book vaccine appointments. It also had compatibility issues as it only worked on the Chrome browser and was not fully compatible with smartphones [2]. Other challenges may include conflicting appointments for same day booking due to prior cancellations, data mismatch for users with same names, etc.  

In this project, we propose a covid screening program that helps businesses and individuals to manage their COVID-19 health status in a pandemic. Through this software, Users will be able to book vaccine appointments, perform covid status screening, manage booking appointments and receive email receipts of booked appointments.

### References 

[1] B. Tang, "COVID-19: An accidental catalyst for change in the Canadian health care system", BC Medical Journal, vol. 62, no. 7, pp. 242-243, 2020. Available: https://bcmj.org/premise-covid-19/covid-19-accidental-catalyst-change-canadian-health-care-system. [Accessed 8 October 2021]. 

[2] C. Ferguson, "What went wrong with America’s $44 million vaccine data system?", MIT Technology Review, 2021. [Online]. Available: https://www.technologyreview.com/2021/01/30/1017086/cdc-44-million-vaccine-data-vams-problems/. [Accessed: 08- Oct- 2021]. 

## Software Requirements
1. Collect the identification information of user using Predefined Dataset of questions and provide unique client identification number for further tracking of status. 

2. To develop an algorithm which can classify user based on given answer and allocate further task to be done. 

   - Symptomatic Users: Ask user to isolate and inform their steward. 

   - Asymptomatic Users (non-vaccinated/Partially): Find suitable slot and allocate appointment of user’s choice. 

   - Asymptomatic Users (vaccinated): Authenticate their vaccination status and terminate. 

3. Create appointment booking system, which can allocate new booking or modify existing booking. 

4. Update and Notify users with e-receipt as acknowledgement. 

5. Create time-stamped reports of the allocated appointments. The report must synchronize & update if appointment status is changed. 

6. Maintain an updated private database of all registered users. 
## Software Design

As the title of the project entails, the program is designed to allow users to perform COVID-19 self-assessment as well as book appointments at timeslots of their liking. To accomplish this, the user will need to provide various inputs to the program, which in turn fulfills various conditions and triggers functions within the program. A flowchart explaining the program’s logic and model can be found in Appendix A. 

Once the program starts, the user is asked if they are a new or returning user. The program will accept 0 for old and 1 for new users. If the user specified that they are a new user, the program will take them to the New User interface. Here, the user will be asked to enter their First & last name, Postal Code, e-mail address, and their Health Card Number. If the user specified that they are old, the program will ask for their Health Card number to check if they are in fact already registered in the program’s database. The program will then perform a simple search for the entered Health Card number in the CSV file where all data is stored and return an error message if not found. If the health card number is not found, an error message will be displayed, and the user will be directed to the New User interface.  

Now the user will be able to access the program’s main interface, which includes 4 options: Book a vaccination appointment, COVID-19 self-screening, manage your appointments, and exit the program. The user will be required to enter a number from 1-4 accordingly.  

If the user selects option 1, they will be taken to the vaccine booking interface. Here, the program will display the earliest available appointment slot, and ask the user if they’d like to choose another date. The program will take inputs of 0 and 1 for no and yes, respectively. If the user responds with yes, the user will be prompted with the available dates and asked to select a date. Selecting a date will reveal the timeslots available for that date.  

If the user selects option 2, they will be directed for self-screening. In this screen, the user will be prompted with a set of COVID-19 screening questions used by Health Canada and Government of Ontario to determine if the user is symptomatic. The determination will be made based on the guidelines provided by Health Canada. If the user is found to be symptomatic, the program will recommend the user to self-isolate and see their healthcare provider and return in 2 weeks to book an appointment. The user will then be taken back to the main interface of the program. 

If the user selects option 3, they will be taken to the appointment management section. Here, the user can view their current appointment, and choose to setup a new appointment. The program will first check if the user has an appointment, and if they do not, they will be taken to the appointment booking section. This part of the program will work similarly to option 1, where the earliest date is displayed and if the user wants to select a new date, they will be prompted with the available dates & asked to select one. 

If the user selects option 4, the program will cease running and close. 

The final part of the program prompts a confirmation to the user on-screen once they have booked an appointment. It will also print a .txt file and pop the receipt document on Notepad to the user for confirmation. The program will then ask the user to select a task, and exit if the user chooses to do so. Please note that the program will store all information entered by the user in a .csv or .txt file. 
 
## Documentation
- [Developer Documentation](https://github.com/owiekris/COVID-19-ASSESSMENT-APPOINTMENT-APPLICATION/wiki/4.-Developer-Documentation)
- [User Documentation](https://github.com/owiekris/COVID-19-ASSESSMENT-APPOINTMENT-APPLICATION/wiki/3.-User-Documentation:-How-to-Use)