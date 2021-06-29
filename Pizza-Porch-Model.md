# Pizza Porch Model

## Building _(model)_

* kitchens (array)

a **Building** can contain one or more **Kitchens**

`// the Food Barn is one of the Buildings at Wickham Farms`

## Kitchen (model)

* name (string)

* building_id (integer)

a **Kitchen** is located inside of a **Building**

`// the "Pizza Porch" is one of the three Kitchens located in the Food Barn`

* food_prepared (array of Prepared Food objects)

Food that is prepared inside of the kitchen. In some cases, food will be sold somewhere other than where it is prepared (not relevant for Pizza, more for Pulled Pork, Doughnuts, Kettle Corn, etc). 

`// in this model, the Pizza Porch only prepares one food: Cheese Pizza`

* pos_menu (array of POS Item objects)

The POS items that are available for sale at the kitchen

`// in this model, "Cheese Pizza: $10" is the only POS menu option
// eventually, the model will expand to offer Combos and drinks
`

## POS Item (model)

* display_name (string)

* price (number)

* food_included (array of Prepared Food objects)

`
// {"Cheese Pizza", $10, [Cheese Pizza]}
// {"Cheese Pizza Combo", $12, [Cheese Pizza, Soda]}
`

## Prepared Food (model)
## 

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

### Paper/Plastic Products (model)

Paper/Plastic Products are used/consumed when making/serving food to the customer

* **Paper/Plastic Products Consumed**: {name, count} 

`1 pizza box`

* **POS Entry**: [Cheese Pizza (description), Cheese Pizza (food included in POS), 0.00 (price)]

## Projections

### Conversion Rate

The percentage of barnyard customers who purchase a meal

### Projected Attendance x Conversion Rate = Projected Sales

`
Thursday 6/24: 
Friday 6/25: 
Saturday 6/26: 
Sunday 6/27: 
`