# 🍲 Diet App

[Versión en español](README.md)

Android app for nutritional modelling, built with Jetpack Compose and Room and focused on the structured management of foods and their composition.

The model revolves around the `ComponenteDieta` (diet component) entity, which represents several types of food: **Simple, Processed, Recipe, Menu and Diet**.

The last three are composite components and allow hierarchical structures. For example, a Menu can contain a Recipe, several simple foods or another nested Menu. An intermediate table handles this recursive relationship.

Each component stores basic nutritional information: carbohydrates, lipids and proteins. For composite components, the app calculates the totals from their ingredients and quantities.

The logic supports:

- Editing components: name, quantity in grams or nutritional values.
- Adding or removing ingredients in composite components.
- Recalculating total calories as the structure and quantities change.

## Main flow

- View a list of stored recipes.
- See the details of each recipe.
- Add or remove recipes.

## 🛠️ Technologies

**Android and Jetpack**
- Jetpack Compose: declarative framework for native interfaces
- Material 3: visual components following Google's design guidelines
- Navigation Compose: navigation without fragments
- Lifecycle + LiveData: lifecycle management and data observation

**Data persistence**
- Room: abstraction over SQLite with annotations and relationships (`room-runtime`, `room-ktx` and the compiler via `ksp`)

**Build**
- Kotlin Symbol Processing (KSP): code generation from annotations, such as Room's
- Gradle with Kotlin DSL

The project includes the JUnit, Espresso and Compose Test dependencies, with only the template tests so far.

## Relational diagram

<img src="assets/diagrama_relacional.jpg" alt="Relational diagram" width="100%"/>

## Screenshots

<img src="assets/interfaces1.png" alt="App screens" width="100%"/>
<img src="assets/interfaces2.png" alt="More app screens" width="100%"/>

## Light and dark themes

<img src="assets/interfaces3.png" alt="Light and dark themes" width="100%"/>
