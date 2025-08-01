# Recipe Creator App: Features & Functionality

Welcome to the hackathon! This document outlines the intended features of the **Recipe Creator** application. Your goal is to get the app working according to this specification.

---

## 1. Home Page

The Home Page is the central hub for browsing all recipes.

### Recipe Display
- All available recipes should be displayed as individual cards in a **grid layout**.

### Search
- A search bar allows users to **filter recipes** by typing in a search query.

### Advanced Filtering

#### Cascading Filters
- Users can filter by **Category** (e.g., `"Dinner"`, `"Dessert"`).
- When a category is selected, a **Cuisine** filter should become active, showing only cuisines relevant to that category.

#### Tag Filtering
- Users can select one or more **tags** (e.g., `"Vegan"`, `"Spicy"`) to refine the recipe list.
- The filtering should be **additive**, showing only recipes that match **all selected tags**.

### Navigation
- A **"Create New Recipe"** button navigates to the Recipe Builder.
- An **"Edit"** button on each recipe card navigates to the Recipe Builder with that recipe's data pre-filled.
- A **"Fork"** button on each recipe card navigates to the Recipe Builder with that recipe's data pre-filled, ready to be saved as a **new, separate recipe**.
- A **"My Pantry"** button navigates to the pantry management page.

---

## 2. Recipe Builder

The Recipe Builder is a **multi-step form** for creating, editing, and forking recipes.

### Create Mode
- Accessed from the **"Create New Recipe"** button.
- The form should be **empty**.
- Upon successful submission, the user should be navigated back to the **Home Page**, and the new recipe should appear in the list.

### Edit Mode
- Accessed from the **"Edit"** button on a recipe card.
- The form should load **pre-populated** with all data from that specific recipe.
- Saving should **update the original recipe**.

### Fork Mode
- Accessed from the **"Fork"** button.
- The form should load **pre-populated** with data.
- Saving should **create a brand new recipe**, not affect the original.

### Multi-Step Form

1. **Details**  
   Basic information like title, description, and calories.

2. **Ingredients**  
   A list of ingredients with their quantity and unit.  
   - Users can add or remove items from this list.  
   - The dropdown for ingredients should be populated from the user's **pantry**.

3. **Instructions**  
   An ordered list of cooking steps.

4. **Metadata**  
   A section to assign a category and add custom tags to the recipe.

### Save as Draft
- A **"Save Draft"** button should be available at all times.
- Saves the user's current progress in the form.

### Load Draft
- If a saved draft is detected when the user enters the builder, a **notification** should appear, giving the option to **load previous work**.

---

## 3. My Pantry Page

This page allows users to manage their personal inventory of ingredients.

### Add/Remove Ingredients
- Users can **add** new ingredients to their pantry list or **remove** existing ones.

### Ingredient Sharing
- The pantry list should be available across the **entire application**.
- When a user adds an ingredient here, it should become available as a **suggestion** in the Recipe Builder's **Ingredients** step.


Recipe Creator App: Features & Functionality

1. Home Page
The Home Page is the central hub for browsing all recipes.
Recipe Display: All available recipes should be displayed as individual cards in a grid layout. Each card should show the recipe's image, title, and other key details.
Search & Filtering: A comprehensive filtering bar should allow users to:
Filter by Category (e.g., "Dinner," "Dessert").
Filter by Cuisine, with options that update based on the selected category.
Filter by one or more Tags. The logic should show recipes that match all selected tags.
Navigation:
A "Create New Recipe" button navigates to the Recipe Builder.
"Edit" and "Fork" buttons on each recipe card navigate to the Recipe Builder, pre-filling the form with that recipe's data.

2. Recipe Builder
The Recipe Builder is a multi-step form for creating, editing, and forking recipes.
Modes of Operation:
Create Mode: Starts with a blank form.
Edit Mode: Loads an existing recipe's data for modification.
Fork Mode: Loads an existing recipe's data to be saved as a new, separate recipe.
Multi-Step Form: The form is divided into four distinct steps:
Details: Basic information like title, description, calories, and an image upload with a preview.
Ingredients: A list of ingredients with quantity and unit. The dropdown for ingredients should be populated from the user's pantry.
Instructions: An ordered list of cooking steps.
Metadata: A section to assign a category and add custom tags.
Draft Management: A "Save Draft" button should save the user's progress. If a draft exists, a notification should allow the user to load it.

3. My Pantry Page
This page allows users to manage their personal inventory of ingredients.
State Sharing: The pantry list must be available across the entire application. When a user adds an ingredient here, it should become available as a suggestion in the Recipe Builder's "Ingredients" step.
Final Goal: The Submission Flow
This is the most critical part of the challenge.
Merge All Form Data: Upon clicking the final "Submit" or "Update" button, the application must correctly consolidate all the data from the four separate steps—including the uploaded image file object—into a single, complete JSON payload.
API Submission: This payload should be sent to a mock API endpoint.
Reflect on Home Page: A successful submission in "Create" or "Fork" mode must navigate the user back to the Home Page, where the new recipe card should immediately appear in the list without requiring a manual page refresh.