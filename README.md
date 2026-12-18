# Lab2_1_Milan
Grade Calculator

A command-line Python program that takes three grades, computes the average, assigns a letter grade, and shows how the result changes with a bonus. Made for CSCC 103: Intermediate Programming, Laboratory Activity 2.1, at Notre Dame of Marbel University.

Features
Averages three subject grades
Converts the average to a letter grade (A, B, C, or F)
Applies a default curve bonus and a custom bonus, both capped at 100
Shows the lowest and highest of the three grades
Rejects grades outside the valid range and asks again
Lets you run another calculation without restarting
Requirements
Python 3.8 or newer. No external libraries are needed.
How to run
Save the program as Lab2_1_Lastname.py.
Open a terminal in the same folder.
Run:
python Lab2_1_Lastname.py
Enter three grades when prompted. Type yes at the end to run again, or anything else to quit.  How it works
add_bonus is called twice: once with the default bonus of 2.0, and once with bonus=10.
lowest_highest returns two values as a tuple, and main() unpacks them into low and high.
A while True loop repeats the program until the user types something other than yes.
Input rules
Each grade must be a whole number from 70 to 100.
Grades outside that range show "Please enter a valid grade." and the program asks for all three again.
Entering text instead of a number stops the program with an error. Handling that is not part of this version.


Denver Milan, BS Computer Science, NDMU
