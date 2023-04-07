# Activation/Deactivation
Done through the button toggle in the 'User Preferences' window.
![image](https://user-images.githubusercontent.com/77180065/230590066-59f4f3b0-fecc-47a9-8d44-91c928d894a4.png)

# How it works
## Part 1 - In the Shadows
The first time you open the application, the feature will automatically check if the user has made any adjustments to the stock yesterday or today. In the case that the user has made their last stock adjustments at least 2 days ago, then the smart feature will automatically activate to deduct the quantities of the item stocks. The amount is based on an algorithm that the developer has designed to adapt to changes in user consumption.
## Part 2 - Out in the Open
The one issue with a purely automatic model is that it can't possibly be fully accurate because our consumption of different items varies day to day. Thus the user needs the ability to adjust the quantities themselves if there are any discrepancies between the inventory in the application and the actual fridge. So if the app detects that the user hasn't made any changes to consumption today (meaning that the smart feature has been toggled on for at least 1 day) it will switch to a different mode which is shown below.
![image](https://user-images.githubusercontent.com/77180065/230592361-db1c6e3e-790f-46bb-9982-c26015ca3ad2.png)
- Mode 1 - Perform Adjustments:
  - In this mode the user should adjust the quantity of their food items to match what is actually in the fridge to ensure that a misprediction by the smart feature doesn't lead to an inaccurate inventory. For this reason only decrements will be permitted in this mode. To exit the mode the user can click the 'Save Adjustments' button. These adjustments will be recorded for the previous day. The user is suggested to perform this early in the day so as not to mix up consumption on different days.
- Mode 2 - Perform Restocking:
  - In this mode the user has no finished adjust the fridge for the changes applied by the smart feature. The user can now only increment the item stocks in the case that they go grocery shopping today. All restockings will be recorded for the day that they are made. In order to return to Mode 1 toggle the same button which would now be labeled with 'Adjust Yesterday's Consumption'.


**And that's all.** Please refer back to this wiki page if you forget the usage pattern of this very convenient feature. The app will also give you hints in the form of popup notifications on how to use this feature so make sure not to overlook those.