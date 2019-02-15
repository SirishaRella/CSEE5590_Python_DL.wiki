**Team ID's: **

**Team Members**
* Rella Sirisha - 30
* Sai Sree Nikitha Pateel - 26
* Mutha,Naga Venkata Satya Pranoop - 23

### Introduction
This report is about the Python basic topics including OOPS concepts.

### Objective
The main aim of the lab work is to create exposure to the Python basic concepts like Lists, Tuples, Dictionary, String operations, Sets,Object Oriented Programming, Web Scraping.Using this concepts below are the tasks performed.
* To perform arithmetic operation and compute the net amount of a bank account based a transaction log from console input.
* To create dictionary with key value pairs as names and subject with list of tuples as input.
* To Find the common and different elements in two lists.
* To Find the longest substring without repeating characters for a given string.
* To Create Airline Booking Reservation System Using OOPS Concepts.
* To program a code which download a web page containing a table using Request library, then parsing the page using Beautifulsoup library and save all the information of the table in a file.

### **1. Compute Net Amount of a bank transaction**

**Approach**: 

* Get the input from user regarding the transactions.
* check if the transaction is deposit or withdrawal.
* If it is deposit then add it to the total amount.
* If it is withdrawal then deduct it from the total amount.
* Display the final total amount.

**Workflow:**

![](https://github.com/NikithaPateel/Python-and-Deep-Learning/blob/master/Lab_Assignments/Lab_1/code%20and%20output/bank_transcation_code.JPG)
 
**Output:**

![](https://github.com/NikithaPateel/Python-and-Deep-Learning/blob/master/Lab_Assignments/Lab_1/code%20and%20output/bank_optput.JPG)

### 2.**Creating dictionary with List of tuples**

**Approach:** 

* Consider list of tuples as input.
* Initialize a dictionary.
* loop though each item in the list.
* Check if the key value is already present in the dictionary. If it exists then append the current value to that key.
* If the key does not exist in the dictionary then add the new key value pair to the dictionary.
* Loop through each key,value pair in the dictionary and print the result.

**Workflow** 

![](https://github.com/NikithaPateel/Python-and-Deep-Learning/blob/master/Lab_Assignments/Lab_1/code%20and%20output/tuple_code.JPG)

**Output**

![](https://github.com/NikithaPateel/Python-and-Deep-Learning/blob/master/Lab_Assignments/Lab_1/code%20and%20output/tuple_output.JPG)

### **3.List Operation to find the elements which are common and not common in the two lists**

**Approach:** 

* Consider two lists as input. One for the Python class and other for the web.
* Convert the given lists into sets and perform the intersection operation to get the common elements in both the lists.
* To get the elements which are not common in both the lists: 
* Perform an Union operation to get the elements in both the lists.
    Get the difference of Union and intersection of both the sets.This displays the 
    uncommon elements in both the lists. 

**Workflow**

![](https://github.com/NikithaPateel/Python-and-Deep-Learning/blob/master/Lab_Assignments/Lab_1/code%20and%20output/list_operations_code.JPG)

**Output**

![](https://github.com/NikithaPateel/Python-and-Deep-Learning/blob/master/Lab_Assignments/Lab_1/code%20and%20output/list_output.JPG)

### **4. Finding the longest sub string without repeating characters**

**Approach**

* Consider an input string.
* Initialize two strings one to store current substring and other to store longest substring.
* Initialize the set to check the repeating characters
* loop through each character in the string and add it to the set and the current substring, if the character is not present in the set.
* If character already exists in the set then empty the set and current substring
* After adding characters to the current substring, check if the length of current substring is greater than the len of the longest substring. If if is greater then update the value of longest substring to the current substring.
* Print the length of the longest substring and its value. 


**Workflow**

![](https://github.com/NikithaPateel/Python-and-Deep-Learning/blob/master/Lab_Assignments/Lab_1/code%20and%20output/longest_substring.JPG)

**Output**

![](https://github.com/NikithaPateel/Python-and-Deep-Learning/blob/master/Lab_Assignments/Lab_1/code%20and%20output/longest_sub_output.JPG)

### **5.Airline Booking Reservation System**

**Approach**

We have created Five Classes Flight, Person, Passenger,Employee and Ticket. We have used Multiple Inheritance to Create Passenger and Employee Classes. Person Class is inherited from Flight and Passenger class and Employee Classes are inherited from Person. We created instances for Flight , Passenger, Employee and Ticket.

**Workflow**

**Flight Class:**To display the Flight details

![](https://github.com/NikithaPateel/Python-and-Deep-Learning/blob/master/Lab_Assignments/Lab_1/code%20and%20output/Flight_class.JPG)

**Person Class:**Inherited from the Flight class.

![](https://github.com/NikithaPateel/Python-and-Deep-Learning/blob/master/Lab_Assignments/Lab_1/code%20and%20output/Person_class.JPG)

**Passenger Class:** Inherited from Person(Inherited from Flight class - Multiple Inheritance).
In the Passenger class we displayed the details of the passenger using method get_travel_details_passenger.

Using method get_travelling_details we displayed the passengers in a particular Flight.
To do this we have used the dictionary to store the details of the flight and passenger names.
We considered Flight_ID an key and Passenger names as values.

![](https://github.com/NikithaPateel/Python-and-Deep-Learning/blob/master/Lab_Assignments/Lab_1/code%20and%20output/passanger_class.JPG) 

**Employee Class:** Inherited from Person Class
In the Employee class we are displaying the travel details of the Employee using get_tavel_details_employee method.

![](https://github.com/NikithaPateel/Python-and-Deep-Learning/blob/master/Lab_Assignments/Lab_1/code%20and%20output/emploee_class.JPG)

**Ticket Class:** It is Inherited from passenger class. Here we are displaying the ticket details of the passenger using get_boarding_pass method. 

![](https://github.com/NikithaPateel/Python-and-Deep-Learning/blob/master/Lab_Assignments/Lab_1/code%20and%20output/ticket_class.JPG)

In the below code we have created instances for the Flight, Passenger,Ticket, Employee 
and called the required methods to display the results which is explained in the output screenshots.

![](https://github.com/NikithaPateel/Python-and-Deep-Learning/blob/master/Lab_Assignments/Lab_1/code%20and%20output/airlines_code.JPG)

**Output**

Displaying the Flight details using method get_flight_details method in Flight Class.

![](https://github.com/NikithaPateel/Python-and-Deep-Learning/blob/master/Lab_Assignments/Lab_1/code%20and%20output/flight_details.JPG)

Displaying the Passenger details using get_passenger_details method in Passenger Class
Here we considered Passenger passport_number as a private data member

![](https://github.com/NikithaPateel/Python-and-Deep-Learning/blob/master/Lab_Assignments/Lab_1/code%20and%20output/travel_details_passanger.JPG)

Displaying list of passengers on a Flight using get_travelling_passangers method

![](https://github.com/NikithaPateel/Python-and-Deep-Learning/blob/master/Lab_Assignments/Lab_1/code%20and%20output/passangers_on_flight.JPG)


Displaying the Employee details using get_details_details method in Employee Class
Here we considered Employee SNN as a private data member

![](https://github.com/NikithaPateel/Python-and-Deep-Learning/blob/master/Lab_Assignments/Lab_1/code%20and%20output/emploee.JPG)

Displaying the Boarding pass using get_boarding_pass_details in Ticket Class

![](https://github.com/NikithaPateel/Python-and-Deep-Learning/blob/master/Lab_Assignments/Lab_1/code%20and%20output/ticket.JPG) 

### **6. Downloading a webpage containing a table and saving the information to a file**

**Approach:** 

* Download the webpage. Scrape the webpage using Beautifulsoup.
* Find the table in the html doc obtained after scraping.
* Open a text file ,loop though each row in the table and add the content in to a text file.

**Workflow**

![](https://github.com/NikithaPateel/Python-and-Deep-Learning/blob/master/Lab_Assignments/Lab_1/code%20and%20output/webScraping_code.JPG)

**Output**

![](https://github.com/NikithaPateel/Python-and-Deep-Learning/blob/master/Lab_Assignments/Lab_1/code%20and%20output/web_output.JPG)

### Conclusion:
Performing these tasks gave us keen understanding about the manipulations of lists, tuples, strings, concepts of Object-Oriented Programming and Web Scrapping and how it is useful in real world applications. These tasks kick started our problem solving and logical thinking skills. 

### References: 

* https://www.geeksforgeeks.org/python-programming-language/
* https://www.tutorialspoint.com/python/python_dictionary.htm
