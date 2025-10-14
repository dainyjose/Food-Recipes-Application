# Food Recipes App

A React Native mobile application for managing food recipes. Users can view, add, edit, delete, and mark recipes as favorites. Built using React Native, Redux, AsyncStorage, and React Navigation.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Features](#features)
- [Folder Structure](#folder-structure)
- [Screens](#screens)
- [Technologies Used](#technologies-used)
- [Installation](#installation)
- [Usage](#usage)
- [Tasks Completed](#tasks-completed)

---

## Project Overview

This app provides a platform for users to browse, create, and manage food recipes. Users can:

- Browse recipes by categories.
- View detailed information about each recipe.
- Mark recipes as favorites and view them in a dedicated section.
- Add custom recipes with title, image, and description.
- Edit and delete previously added recipes.
- Persist data locally using AsyncStorage.

---

## Features

- **CRUD Operations:** Create, Read, Update, Delete recipes.
- **Favorites:** Mark recipes as favorite using Redux state management.
- **Navigation:** Smooth screen navigation using React Navigation.
- **Responsive UI:** Layouts using `react-native-responsive-screen`.
- **Local Storage:** Recipes persist using AsyncStorage.
- **Custom Recipes:** Users can add their own recipes.

---

## Folder Structure

```
/FoodRecipesApp
├── /assets
├── /components
│ └── Categories.js
├── /redux
│ └── favoritesSlice.js
├── /screens
│ ├── WelcomeScreen.js
│ ├── HomeScreen.js
│ ├── RecipeDetailScreen.js
│ ├── CustomRecipesScreen.js
│ ├── RecipesFormScreen.js
│ ├── MyRecipeScreen.js
│ └── FavoriteScreen.js
├── App.js
└── package.json
```

---

## Screens

1. **WelcomeScreen:** App introduction screen.
2. **HomeScreen:** Browse recipes by category.
3. **RecipeDetailScreen:** Detailed view of a recipe.
4. **CustomRecipesScreen:** View details of a custom recipe and mark as favorite.
5. **RecipesFormScreen:** Add or edit a recipe.
6. **MyRecipeScreen:** View user-added recipes and perform CRUD operations.
7. **FavoriteScreen:** View all favorite recipes.

---

## Technologies Used

- React Native
- Redux (for favorite recipes management)
- AsyncStorage (local data persistence)
- React Navigation (screen navigation)
- react-native-responsive-screen (responsive layout)

---

## Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/dainyjose/Food-Recipes-Application.git
   cd Food-Recipes-Application
   ```

2. Install dependencies:

   ```bash
   npm install
   # or
   yarn install
   ```

3. Run the app:

   ```bash
   npx react-native run-android

   # or

   npx react-native run-ios
   ```

---

## Usage

- Browse Recipes: Navigate through HomeScreen and Categories.
- View Details: Tap a recipe card to see full details.

- Add Custom Recipe: Go to MyRecipeScreen → Add New Recipe.

- Edit/Delete Recipe: Use the Edit/Delete buttons on MyRecipeScreen.

- Favorite Recipes: Tap the heart icon in CustomRecipesScreen.

---

## Tasks Completed (Coursera Lab)

- Setting up the development environment.

- Understanding folder structure.

- Implemented WelcomeScreen component.

- Implemented navigation system using React Navigation.

- Created HomeScreen component.

- Completed Categories component and recipes.js.

- Created RecipeDetailScreen component.

- Implemented Redux store for favorites (favoritesSlice).

- Created FavoriteScreen component.

- Implemented RecipesFormScreen for adding/editing recipes.

- Created CustomRecipesScreen for viewing and favoriting custom recipes.

- Integrated CustomRecipesScreen and RecipesFormScreen in MyRecipeScreen.

- Implemented full CRUD operations with AsyncStorage persistence.

- Tested app functionality and navigation.

- Optional: Verified output on Expo Snack.

---

## 🧑‍💻 Author

**Dainy Jose**  
[GitHub](https://github.com/dainyjose) | [LinkedIn](https://linkedin.com/in/dainyjose)
