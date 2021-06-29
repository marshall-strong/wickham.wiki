# Pizza Porch Model

## Building/Kitchen Model

* **Building**: Food Barn

* **Kitchen**: Pizza Porch 

* **Food Prepped**: Cheese Pizza

## Food Model

* **Recipe**: [Food Produced, Quantity produced by recipe, Ingredients, Directions]

* * **Ingredients**: (a property of the Recipe) [ingredient name, IngredientQuantity]

* * * **IngredientQuantity**: [numeric quantity, unit of measurement]

### Pizza Recipe
`[
Cheese Pizza, 
1 pizza, 
[ [crust, [1,count]], [sauce, [2,ounces]], [cheese, [1,cup] ],
"Here are the steps for making a pizza...",
]`

### Paper/Plastic Products

* **Paper/Plastic Products Consumed**: {name, count} 

`1 pizza box`

* **POS Entry**: [Cheese Pizza (description), Cheese Pizza (food included in POS), 0.00 (price)]
