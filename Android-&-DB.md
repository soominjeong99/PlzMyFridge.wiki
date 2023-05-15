# Android
## Development Environment
* Android Studio Bumblebee | 2021.1.1 Patch 2

## Application Version
* minSdkVersion 16
* targetSdkVersion 30

# Database
* We use SharedPreferences for storing data in an Android application.

## SharedPreferences
* Used to store and retrieve key-value pairs of simple data such as user preferences, app settings, and other small bits of information.
* Can be used to share data between applications, making it useful for sharing state information between applications.
* Data is persisted even when the application is closed or restarted

### What is the advantages of using SharedPreferences?
**1. Simple and Easy to Use**
> SharedPreferences is a simple and easy-to-use mechanism for storing and retrieving data in an Android application. It does not require a lot of code to get started, and it is easy to integrate into your application.  

**2. Lightweight**
> SharedPreferences is a lightweight storage mechanism that is suitable for storing small amounts of data. It does not consume a lot of resources, so it is ideal for use on mobile devices.  

**3. Persistent Data Storage**
> SharedPreferences is designed to store data persistently, which means that the data will be available even after the application is closed or restarted. This makes it ideal for storing user preferences or other application settings.  

**4. Easy to Share Data Between Applications**
> SharedPreferences can be used to share data between applications, making it easy to share state information between applications. This can be useful in situations where multiple applications need to access the same data.  

**5. Built-In Support for Primitive Data Types**
> SharedPreferences has built-in support for primitive data types, such as boolean, float, int, long, and String. This makes it easy to store and retrieve data of different types.  

### What are we using for SharedPreferences?

![shared](https://github.com/soominjeong99/PlzMyFridge/assets/79966717/00e3fa46-f465-4657-a349-a0122cbc3e91)

* Save simple data such as utensils and ingredients in the refrigerator
* Match ingredients to the recipes for cooking
* Check which utensils and ingredients users have  
-> If these information recorded to app, it will be maintained until xml files are deleted
* Freely enter data regardless of the network for managing personal and small data such as user's refrigerator ingredients and kitchen utensils

