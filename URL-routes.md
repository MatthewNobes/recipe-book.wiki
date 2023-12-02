# Purpose

Some of the URL's in the system currently differ in structure, format and type style, this should be fixed before it leads to bigger problems down the line. See ticket [#225](https://github.com/MatthewNobes/recipe-book/issues/225) for more details.

# Current routes

All the following routes currently defined in the `Router.js` file. 

- `/` home page
- `/Login` login page
- `/add` add recipe page
- `/edit/:recipeID` edit a recipe form
- `/category/:category` view all recipes in a category
- `/ViewRecipe/:recipeID` view a recipe
- `/Admin` admin home page
- `/Admin/UnitsAdmin` units administration page
- `/Admin/Roles` role admin page
- `/Admin/UserManagement` user admin page
- `/Settings` setting home page
- `/RecommendRecipe` recommend a recipe form 
- `/Settings/About` about app page
- `/Settings/MyAccount` account management page
- `/Favourites` users favourite page
- `/Categories` opens the categories page
- `/browse` browse recipe page with search bar
- `*` 404 page

# URL policy 

- All url's should start lowercase and if they feature multiple words, these should be separated using camel case 
	- e.g. `/myAccount`
- Avoid using the primary purpose of the app in the url such as `/viewRecipe`, instead just use `/view` or if need be, nest it under it instead `/recipe/view/`
- All url parameters should be as descriptive as possible, if its passing an ID it should be clear its an ID
	- e.g. `/category/:categoryID` rathe than `/category/:category`

# New routes

The routes have been updated to comply with these new rules as follows: 

- `/` home page
- `/login` login page, previously `/Login`
- `/add` add recipe page
- `/edit/:recipeID` edit a recipe form
- `/category/:category` view all recipes in a category, category name is passed in rather than the id
- `/view/:recipeID` view a recipe, previously `/ViewRecipe/:recipeID`
- `/admin` admin home page, previously `Admin`
- `/admin/units` units administration page, previously `/Admin/UnitsAdmin`
- `/admin/roles` role admin page, previously `/Admin/Roles`
- `/admin/users` user admin page, previously `/Admin/UserManagement`
- `/settings` setting home page, previously `/Settings`
- `/recommendRecipe` recommend a recipe form, previously `/RecommendRecipe`
- `/settings/about` about app page, previously `/Settings/About`
- `/settings/myAccount` account management page, previously `/Settings/MyAccount`
- `/favourites` users favourite page, previously `/Favourites`
- `/categories` opens the categories page, previously `/Categories`
- `/browse` browse recipe page with search bar
- `*` 404 page

## Future routes 

The following routes have ben identified for future use, based of tickets in the backlog.

- `/country/:countryID` reserved for [#208](https://github.com/MatthewNobes/recipe-book/issues/208)
- `/register` reserved for [#210](https://github.com/MatthewNobes/recipe-book/issues/210)
- `/archived` reserved for [#207](https://github.com/MatthewNobes/recipe-book/issues/207)
- `/play/:recipeID` reserved for [#92](https://github.com/MatthewNobes/recipe-book/issues/92)
- `/vegetarian` reserved for [#213](https://github.com/MatthewNobes/recipe-book/issues/213)
- `/vegan` reserved for [#213](https://github.com/MatthewNobes/recipe-book/issues/213)