My task is to make a BMI Calculator. A BMI Calculator helps people to get their Body Mass Index and this is worked out very simply using the formula of: Body Weight KG / Height (M Squared).

Sometimes we may find that BMI, isn't the most accurate. However - this data is produced on a general basis.

Here is a screenshot of my Terminal Output:

<img width="910" alt="image" src="https://user-images.githubusercontent.com/114670402/223002031-6d050fab-dafc-4915-9c96-a9e779ae7f41.png">

Here we can see that the user has the ability enter their weight in KG's or Pounds and then the system will prompt for their weight. 

After this value has been stored in C sharp - they will continue to be asked for their Height. 
In the background a simple calculation will be running using the code:  'double BMI = weight / (height * height);'


Here we can see that error codes occur when the program has been run incorrectly, and the user has not followed the input instructions. 
The reason why is prompts them to start the whole process again is because they may have accidentally pressed the wrong keys.

<img width="835" alt="image" src="https://user-images.githubusercontent.com/114670402/223002229-81fa0d01-3fba-46bb-8125-6ec7666fdcfa.png">

The system also gives detailed information and directs them to the NHS Website. Following this, it also provides them brief information on the background of BMI and why it may be inaccurate.
<img width="1225" alt="image" src="https://user-images.githubusercontent.com/114670402/223004647-3ed316e3-de84-4239-8547-81603e21783b.png">




The following requirements have been requested for this BMI Calculator:

- Allows for the use of KG and LBS.
- Displays a message explaining to BAME groups their extra risks.
- Outputs error message when an invalid number is entered
- Outputs an error message when an invalid choice is entered

You can also see that the BMI is displayed to the user A YELLOW FONT, this font allows the users to clearly see their BMI - without any hassles and makes it quick and visible to the eyes before returning a lot of information and options to the user.


There are some features that I would change on this application for next time:
1) Allow for an SMS to be sent to the user, containing the following; Name, BMI, Height, Weight, Their BMI rating.
2) I would allow the system to round up the BMI to the closest whole number.
3) I think that the application should have Links and menus that ask the user if they wish to have any information, rather then just printing it.
4) The application should automatically reset and straight away allow the user to enter another BMI
5) Once the BMI has been calculated, the data should be put into a variable email template, and then an automated email can be sent to the user or admin with the details and BMI Calculation with links to online guidance and healthcare advice.

