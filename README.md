# STATS506HW1
Homework #1 Repository
Due: Due: Sept 12, 11:59am on Canvas
Find HW #1 here: https://dept.stat.lsa.umich.edu/~jerrick/courses/stat506_f25/ps01.html

Instructions
Review the attribution of sources discussions.
Submit the output of your Quarto document on Canvas, along with a link to your GitHub repository for this assignment.
Unless otherwise explicitly stated, all problems should be solved in R.
Your output file should include all code required to solve the problem. Code folding may be useful to make the output more readable.
If the problem asks a question, answer it by both providing evidence from R output, and from a text answer.
Use a consistent and readable code style for your code. Lack of a consistent and readable code style will negatively affect your grade.
Any functions must be documented. I recommend roxygen but at a minimum, explain what the function does, what its inputs are, and what its output is.
Some of these exercises may require you to use commands or techniques that were not covered in class or in the course notes. You can use the web as needed to identify appropriate approaches. Part of the purpose of these exercises is for you to learn to be resourceful and self sufficient. Questions are welcome at all times, but please make an attempt to locate relevant information yourself first.
If submitting an HTML file, please make sure to make it self-contained.

Problem 1 - Abalone Data
From https://archive.ics.uci.edu/dataset/1/abalone, download the data set about abalones (a type of sea snail). It contains two files of interest - “abalone.data” with the actual rectangular data set, and “abalone.names” with some information about the data. (Both files are plain-text - you can open then in any text editor, including directly in RStudio.)

Import the data into a data.frame in R. Use the information in the “abalone.names” file to give appropriate column names. (Note: Downloading and unzipping the file can take place outside of your submitted document, but importing the file should be in the submission.)

The data contains information on three different sexes of abalone. Report the number of observations belonging to each sex.

Use the data to answer the following questions:

Which weight has the highest correlation with rings?
For that weight, which sex has the highest correlation?
What are the weights of the abalone with the most rings?
What percentage of abalones have a viscera weight larger than their shell weight?
Create a table of correlations between weights and rings, within each sex. The columns should be the four weights, and the rows should be the sexes. (This table does not need to be “fancy” but should clearly identify what each value represents.)

Carry out a series of t-tests to examine whether the number of rings differs across the three sexes. Present the R output and interpret the results. (You may use an existing R function to carry out the t-test, or for minor extra credit, manually write your own calculation of the t-test p-values.)

Problem 2 - Food Expenditure Data
Please download this dataset. It is from a survey of food expenditures. The respondents were asked to record all the money they spent on food in a given week and then report it. We’re going to do some data cleaning to prepare it for an analysis.

Import the data into a data.frame in R. As with the abalone data, you may download the data outside of your submission, but importation should take place inside the problem set submission.

Clean up the variable names. Simplify them.

Restrict the data to those paying in US dollars (USD). Show that it worked by confirming the number of observations before and after restricting the data.

There are a number of issues with this data, likely due to the self-reported nature. For each of the following variables, clean them by removing any row with inappropriate data. For each variable, explain your rules for eliminating rows. For example, for the age variable, you might state “Excluded all minors under the age of 18”. (Note that there is no “right” answer here, the goal is to i) choose reasonable rules and ii) carry out the corresponding code.)

The variable related to age.

The variable related to state.

The four variables related to food expenditures.

The variable related to number of times dining out.

Report your final number of observations after this cleaning.

Problem 3 - Palindromic Numbers
The Collatz conjecture is an unsolved problem in mathematics that asks whether repeating two simple operations on a sequence of numbers will eventually reach 1 for positive integers. The operations are:

 
 
 

For example, for input 5, the sequence is: 5, 16, 8, 4, 2, 1. It has been shown that all integers up to 
 eventually reach 1.

Write function nextCollatz that given a positive integer, computes the next number in its Collatz sequence. Be sure to provide a reasonable error on an invalid input. Be sure to document your function (see instructions above).

Input: A positive integer
Output: A positive integer
E.g.,

> nextCollatz(5)
[1] 16
> nextCollatz(16)
[1] 8

Demonstrate it works by reproducing the examples.

Create a function collatzSequence that returns the Collatz sequence for a given input. Use your nextCollatz function to perform the calculation. Be sure to provide a reasonable error on an invalid input. Be sure to document your function (see instructions above).

Input: A positive integer
Output: A list containing the vector of the entries in the Collatz sequence, beginning at the input and ending at 1; and the length of the Collatz sequence.
E.g.,

> collatzSequence(5)
[1]  5 16  8  4  2  1
> collatzSequence(19)
[1] 19 58 29 88 44 22 11 34 17 52 26 13 40 20 10  5 16  8  4  2  1

Demonstrate it works by reproducing the examples.

Use these functions to find the shortest and longest Collatz sequence starting with values between 100 and 500, inclusive. In the case of ties, report the lowest starting value.

Hints:

Functions can return at any point, not just at the end of the code.
