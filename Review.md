![imple_check](https://github.com/soominjeong99/PlzMyFridge/assets/79966717/c81db80c-7610-4343-9dff-91d90c36b41b)

In the planning stage, a plan was established to implement what would be implemented.  
After the app was created, my team checked if it was properly implemented according to the plan.

## Implemetation of Contents
**1) Provide Recipe**  
-> Recipes should be shown and can be made considering the user's cooking tools and ingredients  
**2) Update User Refrigerator**  
-> Current status of cooking utensils and ingredients that users have is stored in the app  
**3) Shopping**  
-> Link to the online mall and display near mart or convenience store on the map

## Implementation of Technologies
**1) Make UI and Interation**  
![adapter_code](https://github.com/soominjeong99/PlzMyFridge/assets/79966717/3216164f-89a2-43f4-b4ce-c0a07895a7da)
-> _Using UI and Activity_ make application view  
-> For search to ingredient or utensil and show up recipe which can use, we need to _adapter view and adapter code_ this code adapted each Activity for the task.  


**2) Implementation of SharedPreferences**  
![shared](https://github.com/soominjeong99/PlzMyFridge/assets/79966717/dd9c1166-de5e-4ee2-87d8-33dd28cd9e50)
-> _Using SharedPreferences_ to store user data of ingredients and utensils in application  

**3) Map API**  
![map](https://github.com/soominjeong99/PlzMyFridge/assets/79966717/fa4e9584-6150-4d95-9962-41115cf13f30)
-> Using _MAP API_ display location of mart located near user on the map


## Future improvements
### 1) Databases
*  Because the app is now using SharedPreferences to store data, if the number of recipes increases infinitely, the app's capacity will become too large.  
-> **By using Firestore or MySql(DBMS), the capacity of the app itself is reduced and more recipes or data can be stored**.

### 2) More attractive UI
*  **UI should be changed more aethetically peasing and user-friendly** for some reasons:  
1) User satisfaction: A visually appealing and intuitive design can increase user satisfaction. When users can easily understand and use a UI, they are more likely to continue using an app or website.
2) Competitive advantage: A beautiful and intuitive UI can provide a competitive advantage. When competing with other apps or websites that offer similar features, a better UI can be a key factor in creating a superior product.