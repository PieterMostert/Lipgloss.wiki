* Make the error messages clearer.
* Add the ability to automatically maximise or minimise a restriction.
* For the 2d graphing, have a button to the right of the restriction panel that when clicked on, opens a panel with instructions on how to select the two variables, as well as a button that calculates only the region corresponding to two variables, not all the other lower and upper bounds (Before updating the restrictions, you may want to compare several pairs of variables. In this case there's no need to recalculate all the other bounds). Include labels on the axes when the region is calculated, and make sure the numbers along the axes don't overlap. 
* Implement the ability to plot the feasible region corresponding to _any_ two restrictions.
* Clicking `Options > Edit restriction settings`, should open a window that allows you to set default lower and upper bounds for each oxide, ingredient and other restriction.
* Allow users to define custom 'other restrictions'. Users would need to specify an objective function, and a normalization.
* Implement the ability to add other attributes to ingredients, using the restriction editor. Each other attribute will be assigned a variable, and an 'other restriction' corresponding to that attribute will automatically be added. For example, an other attribute could be the percentage of an ingredient having particle diameters between two bounds.
* Fix the headings when scrolling down in the ingredient editor. Add a horizontal scrollbar, and fix the ingredient names when scrolling sideways.
* Allow users to name bounded recipes.
* Allow users to delete saved recipes.
* Import recipes (or oxide compositions of recipes) from external software, and automatically generate a recipe problem where the oxides are constrained to have the same composition as the imported recipe. Let users choose whether they want to do this using UMF, % weight or % mole analyses.
* Convert recipe bounds to actual recipes, and export these to external software. This should only be used when the upper and lower bounds on all ingredients are sufficiently close together.
* Include an 'about box'. 