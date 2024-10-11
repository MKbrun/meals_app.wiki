## Project
<p>
This mobile app was developed as part of a new feature enhancement for a meal-planning application. The project’s goal was to allow users to add custom meals directly from within the app.
<p>

**App Architecture**
<p>
The meal-planning app follows a stateful architecture using Flutter, structured around screens that help users browse, select, and add meals. The app uses StatefulWidget and StatelessWidget components for its UI and state management.

The app already featured a browsing experience where users could view meals by categories or favorites. In this enhancement, a new screen and flow were added to allow users to create custom meals. The updated flow is as follows:

1. HomeScreen: Displays categories and favorite meals.
2. MealDetailsScreen: Shows detailed information about a selected meal, including ingredients and steps.
3. AddMealScreen: A new screen where users can fill out a form to add a meal, including the meal's name, category, ingredients, preparation steps, and additional properties.
<p>

**Code Structure**
<p>
The new feature integrates seamlessly into the existing structure by following the modular design approach used throughout the app. The main components are as follows:

* TabsScreen: Manages navigation between the Categories, Favorites, and the new Add Meal screen.
* AddMealScreen: This new screen contains a form that allows users to input details for a new meal, such as title, category, ingredients, steps, image, and dietary preferences.
* Meal: The main data model for representing meals, which has been expanded to accommodate user-defined meals with added complexity and affordability properties.
<p>

**New Feature Implementation**
<p>
The AddMealScreen uses a form-based approach for user input. Key elements include:

* Title: A TextField for entering the meal’s name.
* Category: A dropdown menu allowing users to select one or more categories.
* Image Picker: Integrates with the device's image library for uploading a meal photo.
* Ingredients & Steps: Multi-item input fields for listing ingredients and preparation steps.
* Additional Meal Attributes: Includes toggles and dropdowns for complexity, affordability, and dietary preferences (e.g., isGlutenFree, isLactoseFree, isVegan, isVegetarian).
<p>

**User Stories**
<p>

* As a user, I want to create a new meal by entering its title, selecting its category, adding ingredients, steps, and other details, so I can expand my meal options.
* As a user, I want the ability to upload an image from my device for my new meal.
* As a user, I want to input additional attributes like the meal's preparation time, complexity, and dietary filters (e.g., gluten-free, vegan).
* As a user, I want an intuitive form submission process where I can see errors if required fields are missing.
<p>

## Work Process
<p>
This feature was implemented as part of a collaborative group assignment, where the group discussed potential new features for the app. After brainstorming and analyzing user needs, the addition of a custom meal feature was chosen as the most impactful enhancement. Key challenges included implementing the image picker, managing state across the meal creation form, and integrating the new meal entry into the existing data structure.
<p>

<p>
Henrik and Mats worked together on developing and implementing the feature. After completing the Udemy course, we focused on making the app's navigation user-friendly, ensuring seamless integration of the new "Add Meal" screen with existing functionality. A significant part of the work was making sure that the custom meals were displayed in the proper categories and that they persisted in the app's state.
<p>