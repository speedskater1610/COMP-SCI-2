# Directions

Complete the practice problems below in your coding workspace. Write all code in the main method of your main file. Any additional methods you write should be in the same class file unless otherwise directed. You should call each method you write from the main method to test and verify its functionality. 


You should be able to talk through and explain each problem. Comment your code, practice good indentation, name variables appropriately, etc. Keep it clean.

---

### Problem 1
Write a code segment that creates an ArrayList of Strings called myClasses, and add the names of each of your classes to the list. Then, print out your class list to the console. 

Note: We can print ArrayLists by simply printing the variable - no additional methods needed!

---

### Problem 2

Create a Scanner called reader in the main method. Use the Scanner to take a user’s input for test scores (doubles) and store them in an ArrayList called userTestScores. Each test score should be between 
[0.0 - 100.0]. If the user enters an invalid score, give them feedback that the score was invalid. The user can finalize their scores by entering the number 999. When the scores are finalized, calculate and print the following data to the console:

* The highest test score from the list
* The lowest test score from the list
* The average of the test scores, rounded to 3 decimal places

---

### Problem 3

Write a method called curveScores, which has an ArrayList<Double> parameter called scores, for test scores, and another double parameter curvePct, for a curve percentage. The method should manipulate the values in scores by increasing them by the percentage specified by curvePct. Call the method and test its functionality by printing the original scores and the updated scores (after the curve has been applied) to the console. 

---

### Problem 4

Write a method called scrubList, which has an ArrayList<String> parameter called tagList, and a String parameter called toRemove. The method should return a new ArrayList of data, which will exclude all instances of toRemove while keeping all other data intact. Call the method and test its functionality by printing the original list and the newly returned list to make sure that all instances of the argument given were removed. 

---

### Problem 5

Write a method called printDataAnalysis, which has an ArrayList<Integer> parameter called intList. The method should check each integer in the list and print out the following data:

* The number of negative values
* The number of odd values
* The number of even values
* The number that occurs the most often in the list

Test the method by using the Scanner reader to have the user enter in integer data until they enter a non-integer value. Call the method for the entered data to verify it functions correctly. 

HINT: The Scanner method hasNextInt() returns true if the data entered can be read as an int, and false if it cannot…

---

### Problem 6

Write a method called checkGroupingSymbols, which has a String parameter called symbolSequence. The method should return true if the grouping symbols in symbolSequence are properly opened / closed. For example, the sequence `{()}` would return true, `[(())]` would return true, `{(})` would return false, and `{[()]` would return false. Test the method by taking a user’s input for a grouping symbol sequence and feeding their data into the method. 

HINT: You could consider using the split() method to separate the symbols into a String[] and mapping that data into an ArrayList<String> to work with it…
