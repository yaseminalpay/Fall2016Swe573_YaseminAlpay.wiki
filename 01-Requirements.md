##General description
In this project an application to track food consumption and activities will be developed. Based on this data, the app will provide the user information about their performance in a given time interval. The USDA Food
Database will be used as an external DB to fetch food related nutritional data.

##Functional Requirements
1. User must sign in/out to the system.
  1. User should sign in to the system using e-mail and password.
  2. If the user doesn't have an account yet, he/she will sign up using e-mail and password. This e-mail will be unique for all the users in the system. After sign up, user must create a profile. 
  3. User should be able to sign out.
  4. If the user doesn't remember the password, he/she should be able to recover the password by typing e-mail. Recover link should be sent to the user's e-mail.
2. User must have a profile.
  1. User must create a profile after sign up.
    1. User should enter following information when creating profile:
      * User Name (Mandatory)
      * Name (Mandatory)
      * Date of birth (Mandatory)
      * Gender 
      * Height (Mandatory)
      * Weight (Mandatory)
      * Desired weight
      * Notes (Free text)
    2. BMI should be calculated automatically by the formula BMI = Mass(kg) / Height(m)^2.
  2. User should be able to update the profile.
    1. User should be able to update weight as they lose or gain weight. 
    2. BMI should not be editable manually but should be calculated again if weight or height information is changed.
3. User should have goal calories and the amount of macro/micronutritions for the day.
    1. Initially, goal calorie should be calculated automatically by the user's weight, height and gender info.
    2. If the user wants to change these goals, he/she should be able to do so.
3. User must have a food log where he/she can enter food and view its details.
    1. User should search for food from USDA database. User should enter the food name and possible list should appear.
    2. User should also add food from "My Meals". (see Functional Requirement-4)
    3. Frequently searched food items should appear on the top of the list. 
    4. Search result (food list) should contain food name with nutritional info. (Macronutrients like protein, carb, fat and micronutrients like iron, calcium etc. )
    5. After user finds the food from the list, he/she should choose the quantity of the food. The unit of the quantity of the food may change with respect to what is provided in USDA database. Total calorie of the item will be calculated by quantity and food automatically.
    6. User should enter food to today's log. He/she can also view the log and edit the log (Deleting existing items and edit items' quantities)
    7. The food log should contain the brief information about the food. (Food name and calories only). User should view all the macronutrition and micronutrition details of the food items in the log by clicking the item in the log. 

4. My Meals: User should create his/her own meals.
   User should be able to prepare special meals. Meal contains more than 1 food, so it will be easier for the user to add these food to the log, if the user has a habit of eating similar food everytime (The user will add the meal, instead of adding every food in the meal one by one).
 
5. User should be able to see the goal calorie and goal nutrition info for the day. System will give feedback to the user of the consumption of calorie, macronutrition values (fat, carb, protein) and micronutrition values as percentage. 

     Example: 

          * You have consumed %60 of your goal calorie. %40 (1100 cal) left. 

          * You have consumed %45 of your goal fat. %55 (170 gr) left.

     Above example indicates the approach, representation of the data may change. (Bar charts, pie charts etc)

6. User should be able to add information about energy consumed. 
    1. User should search for the activity type in the system.
    2. User should find the type of activity in the possible list.
    3. Frequently searched activities should appear on the top of the list. 
    4. User should select the activity and total time and add it to the activity log. Total energy expenditure should be calculated according to this information.
    5. In the activity log, items will be shown as:

            1 hour 10 min of Running. (-150 cal)    

7. Food & energy updates must be kept as a history.

  User should see the food & activity log. He/she can pick a date to see how many calories spent, what was eaten and which sport was done that day. This log will be similar to today's log, only difference is that user can pick the date. Items can be edited and deleted, like in "Today's Log."

8. User should see the progress of the following items on a graph for a given time period:
    * Carbohydrate intake
    * Fat intake
    * Protein intake
    * Iron intake
    * Calcium intake
    * Sodium intake
    * Vitamin C intake...
    * Any other micronutrients possible and
    * Energy expenditure.

  User should pick the dates and one of the options of this list in order to see the progress of these values in a time period.
    
9. The system should keep the attention of the users by using "The Daily Streak System".

  **The Daily Streak System**

    If the user can maintain the goal calories with %15 offset, he/she will gain the healthy day streak. This will indicate how many days the user is succesful of staying healthy. 

      Example: 

        * Janis is the user of our system and her goal calorie for a day is 1200. 
        * She spent total of 1300 cal yesterday and 1150 cal the day before. 
        * The system will say: "2 Day Streak". 
        * If she spends 1400 cal today, her streak is lost. 
        * If she stays between 1020 - 1380 cal (%15 offset from 1200 cal) she will 
        gain one more streak and the system will say "3 Day Streak" tomorrow.

##Nonfunctional Requirements
1. Metric system will be used for quantities.

##Other Requirements
1. Using an API in the system is mandatory.
2. The system will be developed using Tomcat/Java.


For user mockups, please click [here](https://github.com/yaseminalpay/Fall2016Swe573_YaseminAlpay/wiki/01.01-Mockups).


