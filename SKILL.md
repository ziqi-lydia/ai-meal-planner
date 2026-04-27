---
name: ai-meal-planner
description: AI-powered weekly meal planning with dietary restriction support, auto-generated grocery lists, nutrition tracking, and recipe discovery from the web.
version: 1.0.0
author: ziqi-lydia
tags: [meal-planning, nutrition, grocery, recipes, diet, cooking, health]
---

# AI Meal Planner

Plan your entire week of meals in minutes. Tell Sai your dietary preferences, household size, cooking skill level, and time constraints -- get a complete meal plan with recipes, a consolidated grocery list, and nutrition breakdown. All recipes are sourced from real cooking sites with verified ratings.

---

## Prerequisites

```javascript
// Connect Google services for meal plans and grocery lists
await requestApproval({
  reason: "Need Drive access to save meal plans and recipe collections",
  type: "service_auth",
  payload: { provider: "google", service: "drive" }
})

await requestApproval({
  reason: "Need Calendar access to add meal prep reminders",
  type: "service_auth",
  payload: { provider: "google", service: "calendar" }
})
```

Browser access is required for recipe research.

---

## Commands

### `/mealplan` -- Generate Weekly Meal Plan

**Trigger**: User says "plan my meals this week", "create a meal plan", "what should I eat this week".

**Parameters**:
- `days`: Number of days to plan. Default: 7. Options: 3, 5, 7, 14.
- `meals`: Which meals to plan. Default: "dinner". Options: "breakfast", "lunch", "dinner", "all", "lunch+dinner".
- `servings`: Household size / servings per meal. Default: 2.
- `diet`: Dietary restrictions (optional, multiple allowed). Options: "vegetarian", "vegan", "keto", "paleo", "mediterranean", "gluten-free", "dairy-free", "low-carb", "low-sodium", "halal", "kosher", "nut-free".
- `allergies`: Specific food allergies (optional). e.g., "peanuts, shellfish, soy".
- `cuisine`: Preferred cuisines (optional). e.g., "Italian, Mexican, Asian, American".
- `skill`: Cooking skill level. Default: "intermediate". Options: "beginner" (30 min max, simple techniques), "intermediate" (45 min, moderate techniques), "advanced" (no limits).
- `budget`: Weekly grocery budget (optional). Options: "budget" (~$50-75/week for 2), "moderate" (~$75-120), "premium" (~$120+).
- `prep_time`: Max weeknight cooking time. Default: "45 min". Options: "20 min", "30 min", "45 min", "60 min", "no limit".
- `preferences`: Additional preferences (optional). e.g., "high protein", "batch cooking friendly", "kid-friendly", "one-pot meals".

#### Workflow

##### Step 1: Build Dietary Profile

```javascript
var profile = {
  days: 7,
  mealsPerDay: ["dinner"], // or ["breakfast", "lunch", "dinner"]
  servings: 2,
  restrictions: [], // dietary restrictions
  allergies: [], // hard no's -- never include these
  cuisinePreferences: [], // weighted preferences
  skillLevel: "intermediate",
  maxPrepTime: 45, // minutes
  budget: "moderate",
  preferences: [], // soft preferences
  leftoverStrategy: "use-leftovers" // or "no-repeats"
}
```

##### Step 2: Generate Meal Assignments

Design the weekly meal plan following these principles:

**Variety rules**:
- No cuisine repeated on consecutive days
- No protein repeated on consecutive days (e.g., chicken Mon and Tue)
- At least 2 vegetable-forward meals per week (even for non-vegetarians)
- Balance between quick meals (Mon/Wed/Fri) and more involved cooking (weekends)
- At least 1 "batch cook" opportunity (cook once, eat twice -- e.g., Sunday stew reused in Tuesday's tacos)

**Nutrition balance** (per day targets for adults):
- Protein: 50-100g
- Fiber: 25-35g
- Vegetables: 3-5 servings
- Variety of colors (red, green, orange, purple) across the week

**Time-aware scheduling**:
- Monday/Wednesday: Quick meals (under 30 min) -- weekday hustle
- Tuesday/Thursday: Moderate meals (30-45 min)
- Friday: Fun/comfort food
- Saturday: More elaborate cooking allowed
- Sunday: Batch cooking / meal prep session

##### Step 3: Find Real Recipes

For each meal, search recipe sites for verified, high-rated recipes:

```javascript
var recipeSources = [
  "https://www.allrecipes.com/search?q=",
  "https://www.bonappetit.com/search?q=",
  "https://www.seriouseats.com/search?q=",
  "https://www.budgetbytes.com/?s=",
  "https://cookieandkate.com/?s="
]

var page = await browser.newtab()

for (var meal of mealPlan) {
  var searchQuery = meal.name + " " + profile.restrictions.join(" ") + " recipe"
  
  // Search for recipes
  await page.goto({ url: recipeSources[0] + encodeURIComponent(searchQuery) })
  await page.wait({ waitTime: 2 })
  var snap = await page.snapshot()
  
  // Extract recipe details:
  // - Title, URL, rating, review count
  // - Prep time, cook time, total time
  // - Servings (adjust to match profile)
  // - Ingredients list
  // - Step-by-step instructions
  // - Nutrition info per serving
}
```

**Recipe selection criteria**:
- Rating: 4.0+ stars minimum
- Reviews: 50+ reviews for reliability
- Prep time: Within user's max
- Ingredients: No allergens, matches dietary restrictions
- Complexity: Matches skill level

##### Step 4: Build Meal Plan Output

```markdown
## Weekly Meal Plan: [Date Range]
**Diet**: [Restrictions] | **Servings**: [X] | **Budget**: [Level]

---

### Monday
**Dinner**: [Meal Name] (30 min)
- Cuisine: Italian | Protein: Chicken | Calories: ~550/serving
- Recipe: [Source Name](URL)
- Key ingredients: [3-4 main items]

### Tuesday  
**Dinner**: [Meal Name] (40 min)
- Cuisine: Mexican | Protein: Black beans | Calories: ~480/serving
- Recipe: [Source Name](URL)
- Key ingredients: [3-4 main items]
- Note: Uses leftover [ingredient] from Monday

...

### Sunday
**Dinner**: [Meal Name] (60 min) -- Batch Cook
- Makes: 6 servings (save 4 for Monday/Tuesday lunches)
- Cuisine: Asian | Protein: Tofu | Calories: ~520/serving
- Recipe: [Source Name](URL)

---

### Weekly Nutrition Summary
| | Avg Calories | Protein | Fiber | Servings of Veg |
|---|---|---|---|---|
| This plan | ~550/meal | 35g | 12g | 3.5 |
| Recommended | 500-700 | 25-40g | 8-12g | 3-5 |
```

---

### `/grocery` -- Generate Grocery List

**Trigger**: User says "make my grocery list", "what do I need to buy", "shopping list for this week".

**Parameters**:
- `plan`: Meal plan to generate list from (or "latest")
- `pantry`: Items user already has (optional). e.g., "olive oil, salt, pepper, rice, soy sauce"
- `store`: Preferred grocery store (optional). For aisle organization.

#### Workflow

##### Step 1: Extract All Ingredients

```javascript
// Aggregate ingredients across all meals
// Combine quantities for shared ingredients
// e.g., Monday needs 1 onion, Wednesday needs 2 onions = 3 onions total
var allIngredients = {}

for (var meal of mealPlan) {
  for (var ingredient of meal.ingredients) {
    if (allIngredients[ingredient.name]) {
      allIngredients[ingredient.name].quantity += ingredient.quantity
    } else {
      allIngredients[ingredient.name] = {
        quantity: ingredient.quantity,
        unit: ingredient.unit,
        category: ingredient.category // produce, protein, dairy, pantry, etc.
      }
    }
  }
}
```

##### Step 2: Remove Pantry Staples

```javascript
// Filter out items user already has
var pantryStaples = ["salt", "pepper", "olive oil", "butter", ...]
var toBuy = Object.entries(allIngredients)
  .filter(([name]) => !pantryStaples.includes(name.toLowerCase()))
```

##### Step 3: Organize by Store Section

```markdown
## Grocery List: [Date Range]
**Total estimated cost**: $XX-$YY

### Produce
- [ ] Onions (3)
- [ ] Bell peppers, mixed colors (4)
- [ ] Broccoli (2 crowns)
- [ ] Garlic (1 head)
- [ ] Lemons (3)
- [ ] Fresh basil (1 bunch)

### Protein
- [ ] Chicken thighs, boneless (2 lbs)
- [ ] Ground turkey (1 lb)
- [ ] Firm tofu (1 block)
- [ ] Eggs (1 dozen)

### Dairy & Refrigerated
- [ ] Greek yogurt, plain (32 oz)
- [ ] Parmesan cheese (4 oz)
- [ ] Heavy cream (1 pint)

### Grains & Pasta
- [ ] Spaghetti (1 lb)
- [ ] Tortillas, flour (8-pack)
- [ ] Brown rice (2 lbs)

### Canned & Pantry
- [ ] Black beans (2 cans)
- [ ] Crushed tomatoes (28 oz can)
- [ ] Coconut milk (1 can)

### Frozen
- [ ] Frozen corn (1 bag)
- [ ] Frozen berries (for smoothies)
```

##### Step 4: Save to Google Sheets

```javascript
var grocerySheet = await google.sheets.createSpreadsheet({
  title: "Grocery List - Week of " + weekStart,
  sheets: ["Shopping List", "Meal Plan", "Recipes"]
})

// Shopping list with checkboxes
await google.sheets.updateValues({
  spreadsheetId: grocerySheet.id,
  range: "Shopping List!A1",
  values: [
    ["Section", "Item", "Quantity", "Est. Price", "Bought?"],
    ...groceryItems.map(item => [item.section, item.name, item.quantity, item.estPrice, ""])
  ]
})

// Full meal plan on separate tab
// Full recipes on separate tab
```

---

### `/recipe` -- Find Specific Recipes

**Trigger**: User says "find a recipe for [dish]", "how to make [food]", "recipe for [ingredients I have]".

**Parameters**:
- `query`: What to cook (dish name or available ingredients)
- `diet`: Dietary restrictions (same as mealplan)
- `time`: Max cooking time (optional)

Searches recipe sites, returns top 3-5 options with full details.

---

### `/nutrition` -- Nutrition Analysis

**Trigger**: User says "how many calories in [meal]", "nutrition for today's plan", "macro breakdown".

Analyzes nutrition data from recipes:
- Per-meal breakdown (calories, protein, carbs, fat, fiber)
- Daily totals vs. recommended values
- Weekly trends and balance assessment
- Micronutrient highlights (iron, vitamin C, calcium, etc.)

---

### `/mealprep` -- Meal Prep Guide

**Trigger**: User says "help me meal prep", "Sunday meal prep plan", "batch cooking guide".

Generates a step-by-step meal prep schedule:
1. What to prep in advance (wash, chop, marinate, pre-cook)
2. Time-blocked prep schedule (e.g., "2:00-2:30 PM: chop all vegetables")
3. Storage instructions (which containers, how long each item lasts)
4. Reheating instructions for each prepped meal
5. Calendar reminder for prep day

```javascript
await google.calendar.createEvent({
  summary: "Meal Prep Sunday",
  start: sundayAt2pm,
  end: sundayAt5pm,
  description: prepScheduleText
})
```

---

## Smart Features

### Leftover Intelligence
- Tracks which meals produce leftovers
- Plans next-day meals to use leftover ingredients (e.g., roast chicken Sunday → chicken fried rice Monday)
- Reduces food waste by incorporating perishable ingredients across multiple meals

### Seasonal Awareness
- Prioritizes in-season produce for better flavor and lower cost
- Adjusts recommendations by month (soups/stews in winter, salads/grills in summer)
- Highlights farmers market opportunities

### Budget Optimization
- Estimates per-meal cost based on average grocery prices
- Suggests budget swaps (e.g., "swap salmon for tilapia to save $8")
- Identifies bulk-buy opportunities (items used across 3+ meals)
