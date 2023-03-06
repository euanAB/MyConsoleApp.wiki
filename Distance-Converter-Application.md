My assignment was to create a Distance Converter using C#.

The requirements of the Application are as follows:

- Prompt the user to select which unit to convert from (Miles, Feet or Metres)
- Prompt the user to select which unit to convert to (Miles, feet or Metres)
- Convert the from distance entered into the to distance using the selected units.
- Output the distance in the to distance units.
- Output an error message when an invalid distance is entered
- Output an error message when an invalid unit choice is entered

Following the assignment brief. I have been able to complete all of these features and have therefore exceeded the basic reuqirments requested. 

All of the features work and have been tested, it followed through as below:

- User enters a number value (conditional; error given if not a number)
- User specifies the unit of measurement they entered in step 1.
- System prompts users which conversion method they want to use. 
- System outputs the converted value from Entry point 1 into the specified value in step 3.


## Workflow and UML
<img width="1297" alt="image" src="https://user-images.githubusercontent.com/114670402/222998542-ad48db27-4f9c-4983-8d8c-26e74c4c4f23.png">

Here you can see the application work through and logic. 



## Work and folders
<img width="998" alt="image" src="https://user-images.githubusercontent.com/114670402/222998698-170d0122-3c49-42fe-af95-b5fb4ab887f5.png">


<img width="576" alt="image" src="https://user-images.githubusercontent.com/114670402/222999374-263b75d0-2b20-445e-8d87-bc711ccc5c2c.png">

Here you can see a working screenshot of my application. 
<img width="601" alt="image" src="https://user-images.githubusercontent.com/114670402/222999556-359cc5ec-698a-465d-a713-70a0f186863e.png">

The above screenshot shows us the following:
- Name on the program
- Entering an invalid number
- Entering an invalid menu option


The application has gone through the following testing:

Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments
-- | -- | -- | -- | -- | --
01 | Miles to Feet | miles = 2.0 | 10560 | 10560 | Works with no issues |  
02 | Feet to Miles | feet = 10560 | 2.0 | 2 |  Works with no issues |
03 | Miles to Metres | metres = 2.0 | 3218.69 | 3218.69  | Works with no issues |
04 | Metres to Miles | metres = 3218.69 | 2.0 | 2  | Works with no issues |
05 | Metres to Feet | metres = 2.0 | 6.56168 | 6.56 |  Works with no issues |
06 | Feet to Metres | feet = 6.56168 | 2.0 |  2 | Works with no issues |

<br class="Apple-interchange-newline">
Testing has been duplicated to ensure fair testing.

# Improvements and Future Developments

1) For the future I wish the allow the use to send the conversion to a user via SMS. this can be done via ClickSend https://developers.clicksend.com.
2) I wish to fix the bug that on the outputs prints the converted and conversion unit measurement as the same.
3) I want to create a web front end for this application that allows it to be used and embedded on a website online, self hosted.
4) A limitation at the moment is that the application dosnt allow for more conversions such as cm's and mm's.
5) For the future I want to allow for the use to print the outputs on a PDF Templated format automatically once the result has been generated.





