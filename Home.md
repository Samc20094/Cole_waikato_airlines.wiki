Welcome to the Cole_waikato_airlines wiki!

# Purpose of the Code:
My code is a simple program representing a booking system for Waikato Airlines. It allows users to enter their name, age, select a destination, and book tickets. The program provides info about ticket prices, details about destinations, and the option to look up passenger information.

# Key Components:

## Typewriter Effect:
This function creates a typewriter effect by printing characters with a delay, providing a more interactive and visually appealing user experience.

<img width="383" alt="image" src="https://github.com/Samc20094/Cole_waikato_airlines/assets/99440010/b811b3bb-51dd-4b0c-baf4-f51d860815d5">


## Airline Class:
It starts with an empty list (passenger_data) to store passengers information and the random seat availability for three destinations: Auckland, Wellington, and Waikato.
It also defines the methods for calculating discounts based on seat availability, applying the discounts to the ticket prices, and ending the program with a farewell message to passengers.

## Info Class:
Initialises when called from the Airline class at the end of the total method and
provides methods to display additional information, such as ticket prices, destination details, and passenger lookup.

## Main Execution:
Initialises separate dictionaries for ticket prices and destination information.
Creates an instance of the Airline class and an instance of the Info class.
Calls the starter method to collect user information, including name and age then
continues the booking process with destination selection, additional travelers, and finalizes with a total price.
Allows users to explore additional information, including ticket prices, destination details, and passenger lookup.

## Code Flow:
User inputs their name and age through the starter method.
The program tells users to select a destination and asks if there is any more passengers.
Discounts are calculated based on seat availability for the passengers destination.
Prices for the standard ticket and what the discounted one are displayed for all passengers as well as a total price for all tickets.
Users can then explore more information or end the program.

<img width="417" alt="image" src="https://github.com/Samc20094/Cole_waikato_airlines/assets/99440010/2fbe6f26-40ad-49e3-8d47-ce2364124388">


# Improvements:

## Code Organization:
My code could benefit from further organisation, possibly by making the functions more robust or separating them further to improve the readability of the code

## Error Handling:
More robust error handling could be added to handle unexpected inputs and dumbassery.

## Consistency:
I could've made things more consistent by ensuring consistent naming of conventions and formatting throughout the code for better code quality.

## Documentation:
I could've added more comments to explain the purpose of each function and class.

# Conclusion:
My code provides a functional airline booking system with a typewriter effect for a more engaging user experience. It offers the flexibility to explore additional information about ticket prices, destinations, and passengers. Further enhancements and refinements can be made for improved clarity and robustness.
