## Project
<p>
This mobile app was developed as part of a new feature enhancement for a meal-planning application. The focus of the recent update was to introduce a search functionality that enables users to find meals based on their title or ingredients.
<p>

**App Architecture**
<p>
The app follows a stateful architecture using Flutter, with well-organized modular components across screens, models, and widgets. The key components are structured into folders: screens, models, widgets, and data.

1. TabsScreen: Acts as the main navigation point, managing transitions between the categories and favorites.
2. MealsScreen: Displays the meals under selected categories and includes a search bar for filtering meals.
3. MealSearchDelegate: Implements the search functionality where users can search for meals based on title or ingredients.
4. MealDetailsScreen: Displays the detailed information of a selected meal, including ingredients and steps.
<p>

**Code Structure**
<p>
The search feature and its associated files are integrated seamlessly into the existing app architecture. Below is the breakdown of the key files:

* data/dummy_data.dart: Contains the dummy data used for meals and categories.
* models/meal.dart & category.dart: Defines the structure of Meal and Category models used throughout the app.
* screens/meals.dart: Contains the MealsScreen which displays available meals and implements the search bar for filtering through meals.
* widgets/meal_search_delegate.dart: Implements the MealSearchDelegate class, handling the search logic and displaying filtered results.
* widgets/meal_item.dart & meal_item_trait.dart: Manages individual meal display and meal attributes (like complexity and affordability) within lists.
<p>

**New Feature Implementation**
<p>
The search feature was added via the MealSearchDelegate, enabling users to search meals by title or ingredients. Key elements include:

* Search Bar: Available from the app's navigation bar on the MealsScreen. The search icon triggers the search functionality.
* Real-time Filtering: As users type in the search bar, meals are dynamically filtered based on the title or ingredients.
* Meal Search Results: The filtered list of meals is displayed as suggestions while typing, and the user can tap on a meal to view its detailed information.
<p>

**User Stories**
<p>

* As a user, I want to search for meals by title or ingredients so that I can quickly find relevant recipes.
* As a user, I want to see real-time search suggestions while typing so that I can get instant results.
* As a user, I want to navigate to the detailed view of a meal from the search results to see its ingredients and steps.
<p>

## Work Process
<p>
This feature was implemented as part of a collaborative group assignment, where the group discussed potential new features for the app. After brainstorming and analyzing user needs, we identified the need for an efficient meal search feature. This required refactoring the MealsScreen to include a search bar and developing the MealSearchDelegate to handle the search logic.
<p>