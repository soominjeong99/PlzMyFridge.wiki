![contents1](https://github.com/soominjeong99/PlzMyFridge/assets/79966717/063cd271-0596-4fc3-a1d9-7a7c3fe4c9d8)

Through a simple application UI, user can use the app conveniently.  
**Our Plz My Fridge app consists of three main parts.**

* **Searching Recipes**
* **My Fridge**  
   -Update ingredients, cooking utensils
* **Shopping**  
   -Link to Online Shopping Mall  
   -Find Nearby Convenience Stores

# 1. Searching Recipes
![contents2](https://github.com/soominjeong99/PlzMyFridge/assets/79966717/fc15a5eb-186e-432a-8f54-f6842d91e92b)
* Our app is an app that recommends recipes **based on the ingredients or cooking utensils the user has**.  
* _If the user does not have any ingredients, a message is displayed indicating that the ingredients are insufficient and the recipe is not displayed._  

![contents3](https://github.com/soominjeong99/PlzMyFridge/assets/79966717/a6c55ba6-5a79-4451-9e2a-fa09cd878062)
* If the user has ingredients, it shows recipes that can be made with the ingredients.
* The user can choose one of the recipes that are shown on the screen.
* The user can cook by following the recipe step by step.

# 2. My Fridge
![contents4](https://github.com/soominjeong99/PlzMyFridge/assets/79966717/adcd4854-1150-46c9-9a8e-0c9dcc9c259e)
* On the top bar, users can select **Refrigerator, Cooking utensils, Shopping Cart, and My Basket**.  
> * _Refrigerator_: Users can add or remove ingredients they have  
> * _Cooking utensils_: Users can add or remove cooking utensils they have  
> * _Shopping Cart_: It functions as a notepad, and you can input ingredients you need or need to buy. It helps you not to forget when shopping.  
> * _My basket_: Users can see at a glance what ingredients are in their refrigerator and what cooking utensils they have.  

![contents5](https://github.com/soominjeong99/PlzMyFridge/assets/79966717/9a1311ad-eac7-45ef-8647-1a10aea5a8d6)
* The screen is configured so that users can put in and take out the ingredients and cooking utensils in their refrigerator.  
* In the current version of the app, the database is managed with sharedPreferences, so for the convenience of management, it is implemented so that users can add or remove from limited ingredients and cooking utensils.


# 3. Shopping
## Link to Online Shopping Mall  
![contents6](https://github.com/soominjeong99/PlzMyFridge/assets/79966717/74717907-0a64-4c44-9bf4-d022d63ddb87)
* The view is configured so that you can move to the online mall site by clicking the buttons.  

## Find Nearby Convenience Stores  
![contents7](https://github.com/soominjeong99/PlzMyFridge/assets/79966717/a7e629b4-efae-4b87-9073-3f8b848a6090)
* Click '내 근처 마트 찾아보기', convenience stores and marts near your current location can be viewed on a map
* Using the **Maps API**, my current location is displayed through a map.  
* Convenience stores and markets near your current location can be viewed on a map by using **Place API** with convenience store and market information.

