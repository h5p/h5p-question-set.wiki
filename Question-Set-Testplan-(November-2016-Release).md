# Question Set Testplan (November 2016 Release)

## Basic functionality 

It is advisable to create at least three or four questions to before running the tests

Test Case Description | Acceptance Criteria | Results | Comments
--------------------- | --------------------| --------| --------
Create Question Set with a Quiz Introduction with all fields filled in and a background image | Text and the image are shown
Add a background image | background image is shown
Change the progress indicator to the 'Textual' style | Progress should be displayed as text on the bottom of Question Set
Set pass percentage a number other than 50 and test failing and passing | Feedback on the final page should be correct
Check that questions types can be reordered | New order shown after saving | 


It is advised to create the following content types before doing the next tests:

- Multiple Choice
- Drag Text
- Mark the Words
- Drag and Drop
- Fill in the Blanks
- True/False

## Advanced Functionality

Test Case Description | Acceptance Criteria | Results | Comments
--------------------- | --------------------| --------| --------
Disable "Show Solution" for at least one subcontent type, Override Override "Show Solution" on Question Set to "Enable"| "Show Solution" shown for all questions
Enable "Show Solution" for at least one subcontent type, Override "Show Solution" on Question Set to "Disable" | "Show Solution" shown for none of the questions
Disable "Retry" for at least one subcontent type, Override Override "Retry" on Question Set to "Retry"| "Retry" shown for all questions
Enable "Retry" for at least one subcontent type, Override Override "Retry" on Question Set to "Retry"| "Retry" shown for none of the questions

# Text Overrides 

TODO

## Subcontent Type Integration 

Pass all regression tests for all possible subcontent types:

Regression Test| Results | Comments
---------------| --------| --------
Multiple Choice |
Drag Text |
Mark the Words |
Drag and Drop |
Fill in the Blanks |
True/False |
