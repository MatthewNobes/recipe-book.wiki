# Release plan 

For this app, there will be regular releases to add and fix this project. The releases will be planned using the milestones feature in GitHub, to view the planned releases click [here](https://github.com/MatthewNobes/recipe-book/milestones). The following section details the types of releases and how their labels are formatted to denote the type of release.

## Major releases 

If there is a massive change to the project, like a rewrite, a major change in technology, a dramatic shift in project goal, or a significant UI update. It is not currently expected that any of these will occur, however, the format has been created to allow for it.

Format: `1.x.x`

## Feature releases 

Feature releases are reserved for when new features or modifications are created. Typically, newly developed features will be pooled together into a feature release. 

Format: `x.1.x`

## Bug fix releases 

Once a feature release has been completed there are often a number of bugs resulting from it, these mini-releases are designed to resolve these bugs. It's expected that these releases will be small batches of issues that can be rolled out much quicker. 

Format: `x.x.1`

# Release 1.0.0

This is the first release of the recipe app, it's a baseline for the project at its original state and allows me to start using the system in anger to see what works and what doesn't. As a result, there will be areas in which it can be improved.

## Feedback 

* Would be nice to set no cook time for recipes where cooking is not required, the chip probably shouldn't show for these recipes either.
* The favorites would be nice to use
* Capitalisation and spacing on the ingredients could be improved
* It's hard to read the ingredients, it would be nice to have a follow-along mode, where you can have the ingredients on big screen and tap through them with an arrow on either side of the screen to backwards or forwards. This would need a button to quickly show the ingredients at any point
* Search would be useful
* Would be nice to know why a recipe cannot be added or updated
* The restraints on the database should align with the yup constraints 
* Seems to be a bug preventing recipes from being updated, occurred when trying to change an image
* On large screens, could do with being able to view more of the description 
* The time chip having a 00 for the hour looks more like its minutes, could do with cutting the first zero off
* Would be nice to have a rating area available when viewing a recipe - would this be personal or global?
* Recipes on the home screen should be random 
* Having a mini list of similar recipes when viewing would be nice, could be done by looking at the same country, similar cook time etc. - should probably sit in the see also section
* Would be nice to recommend recipes that go well with it, like a sauce that might go well with a recipe or a bread - like a try it with 
* Would be nice to be able to add notes to a recipe - the notes section should probably sit below the method but above the see also 
* Would be useful to see when the recipe was added - probably down in the bottom section of the see also 
* The browse page should probably be capped at 100 for safety, when you get to the bottom of the list it should then load 10 or so more
* Colour of the time chips looks odd in orange, 
* A toggleable dark mode is needed
* A bulk cooking option should be settable - probably want to go in a separate part of the creation form for less important info, veg status should move in there too