###General description
In this project an application to track food consumption and activities will be developed. Based on this data, the app will provide the user information about their performance in a given time interval. The USDA Food
Database will be used as an external DB to fetch food related nutritional data.

### User Actions 
1. User will create a profile including: Date of birth, Gender, Height, Weight, Goals (desired weight, nutrition, etc.), Notes
2. User must be able to update the profile.
3. User must be able to update weight as they lose or gain weight. 
4. User must be able to add information about food consumed. User will be able to search and find the type of food and enter the quantity so that the application can determine the nutritional value.
5. User must be able to add information about energy consumed. (Type of activity and duration). The application will
calculate total expenditure.
6. Food & energy updates must be kept as a history.

### The application
1. It will provide ideal requirements for the given profile for calories, gender, height) and BMI (Body Mass Index).
2. The food consumed will be entered using information from an external DB. The USDA Food Database provides a DB as such.
3. Based on the information provided, the system will compute information about the user’s energy intake and output as well as the balance (in terms of calories).
4. It will show information about the food in terms of its weight and percentage of recommended intake (based on published
[recommendations] (http://www.fda.gov/Food/GuidanceRegulation/)).
5. The system will also keep a list of foods that a person has had before (My Foods). The user will be able to search and browse these items and see their details.
6. Finally the system will show the trend of nutritional and energy output for a given interval.
7. The system may be developed using Tomcat/Java or Tornado/Python.

An important consideration is to gain and keep the attention of the users so that they enter data regularly and improve their fitness. User experience must be motivating.

---

### Requirements to Clarify

* Updates on the profile will be kept as history?
* Will user add food and energy, but calorie itself?
* Ideal requirements for the user: calorie intake and activity, or something more?
* About 4 - It will show information about the food in terms of its weight and percentage of recommended intake (based on published [recommendations] (http://www.fda.gov/Food/GuidanceRegulation/).
* Get attention: daily goals, motivating quotes, glass of water, day streak- healthy days etc.
* Fixed meals
* Food combination + my recipe
* C25k program, tracking fitness?
* Progress report