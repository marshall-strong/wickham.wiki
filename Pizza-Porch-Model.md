# Pizza Porch Model

## Models

* **Measurement**
  * quantity _(float)_
  * unit _(string)_

* **Building** 
  * name _(string)_
  * kitchens _(array)_ [Obj:Kitchen]

* **Kitchen**
  * name _(string)_ 
  * food_prepared _(array)_ [Obj:Prepared Food]
  * pos_menu _(array)_ [Obj:POS Item]

* **POS Item**
  * name _(string)_ 
  * price _(float)_
  * food_included _(array)_ [Obj:Prepared Food]

* **Prepared Food**
  * name _(string)_
  * paper_products _(array)_ [Obj:Vendor Product]
  * recipe_quantity_produced _([Obj:Measurement])_
  * recipe_ingredients _(array)_ [Obj:Ingredient]
  * recipe_directions _(string)_

* **Ingredient**
  * name _(string)_ 
  * quantity _[Obj:Measurement]_ 
  * product_used _([Obj:Vendor Product])_
  * storage_temp (integer)
  * cook_temp (integer)

* **Vendor**
  * name (string) 
  * invoices (array) [Obj:Vendor Invoice]

* **Vendor Invoice (Regional)**
  * invoice_date
  * invoice_number
  * bill_to
  * ship_to
  * customer_number
  * customer_order_number
  * release_number
  * ordered_by
  * salesperson
  * csr
  * ship_via
  * terms
  * ship_date
  * order_date

* **Vendor Product (Regional)**
  * order_qty
  * ship_qty
  * description
  * part_no
  * tax
  * unit_price
  * ext_prc
  * _other Product properties not on the invoice..._
  * **subdivisions...**

## Sample Objects
### Measurement
```js
{
  quantity: 2, // (float)
  unit: "ounces", // (string)
}
```
### Building
```js
{
  name: "Food Barn", // (string)
  kitchens: ["PizzaPorchObj", "FreshGrillObj"], // (array) [Obj:Kitchen]
}
```
### Kitchen
```js
{
  name:"Pizza Porch", // (string)
  food_prepared: ["CheesePizzaObj"], // (array) [Obj:Prepared Food]
  pos_menu: ["CheesePizzaPOSObj"], // (array) [Obj:POS Item]
}
```
### POS Item
```js
{
  name: "Cheese Pizza", // (string)
  price: 10.00, // (float)
  food_included: ["CheesePizzaObj"], // (array) [Obj:Prepared Food]
}
```
### Prepared Food
```js
{
  name: "Cheese Pizza", // (string)
  paper_products: ["PizzaBoxObj"], // (array) [Obj:Vendor Product]
  recipe_quantity_produced: {1, "count"}, // ([Obj:Measurement])
  recipe_ingredients: ["CrustObj", "SauceObj", "CheeseObj"], // (array) [Obj:Ingredient]
  recipe_directions: "This is how to make a pizza...", // (string)
}
```
### Ingredient
```js
{
  name: "crust", // (string)
  quantity:{2, "ounces"}, // ([Obj:Measurement])
  product_used: "PizzaCrustVendorProductObj", // ([Obj:Vendor Product])
  storage_temp: "freezer", // (integer)
}
```
### Vendor
```js
{
name: "Regional Distributors Inc", // (string)
invoices: ["RegionalInvoiceObj"], // (array) [Obj:Vendor Invoice]
}
```
### Vendor Invoice (Regional)
```js
{
  invoice_date: "",
  invoice_number: "",
  bill_to: "",
  ship_to: "",
  customer_number: "",
  customer_order_number: "",
  release_number: "",
  ordered_by: "",
  salesperson: "",
  csr: "",
  ship_via: "",
  terms: "",
  ship_date: "",
  order_date: "",
}
```
### Vendor Product (Regional)
```js
{
  order_qty: "",
  ship_qty: "",
  description: "",
  part_no: "",
  tax: "",
  unit_price: "",
  ext_prc: "",
// other Product properties not on the invoice...
// subdivisions...
}
```

### Building _(model)_

* kitchens _(array)_

a **Building** can contain one or more **Kitchens**

`// the Food Barn is one of the Buildings at Wickham Farms`

### Kitchen _(model)_

* name _(string)_

* building_id _(integer)_

a **Kitchen** is located inside of a **Building**

`// the "Pizza Porch" is one of the three Kitchens located in the Food Barn`

* food_prepared _(array) Prepared Food objects_

Food that is prepared inside of the kitchen. In some cases, food will be sold somewhere other than where it is prepared (not relevant for Pizza, more for Pulled Pork, Doughnuts, Kettle Corn, etc). 

`// in this model, the Pizza Porch only prepares one food: Cheese Pizza`

* pos_menu _(array) POS Item objects_

The POS items that are available for sale at the kitchen

```
// in this model, "Cheese Pizza: $10" is the only POS menu option
// eventually, the model will expand to offer Combos and drinks
```

### POS Item _(model)_

* display_name _(string)_

* price _(number)_

* food_included _(array) Prepared Food objects_

```
// {"Cheese Pizza", $10, [Cheese Pizza]}
// {"Cheese Pizza Combo", $12, [Cheese Pizza, Soda]}
```

### Prepared Food _(model)_ 

* recipes _(array) Recipe objects_

* paper_products _(array) Paper Product objects_

### Recipe _(model)_

* prepared_food_id _(foreign key)_
* quantity_produced _(object) Measurement object_
* ingredients _(array) Ingredient objects_
* directions _(string)_

### Ingredient _(model)_

* name _(string)_

* product_id _(foreign key) Food Product_ 

* quantity _(object) Measurement object_ 

a Measurement with both numeric quantity and unit of measure

### Measurement _(model)_

* numeric_quantity (float)

* unit_of_measure (string)

```js
{
  numeric_quantity: 2, 
  unit_of_measure: "ounces"
}
```



```js
// Cheese Pizza Recipe
{
  prepared_food_id: Cheese Pizza id,
  quantity_produced: {numeric_quantity:1, unit_of_measure:"count"},
  ingredients: [ 
    {"crust", ProductObj, {1,"count"}}, 
    {"sauce", ProductObj, {2,"ounces"}}, 
    {"cheese", ProductObj, {1,"cup"}},
  ],
  directions: "Here are the steps for making a pizza...",
}
```

### Paper/Plastic Products (model)

Paper/Plastic Products are used/consumed when making/serving food to the customer

* **Paper/Plastic Products Consumed**: {name, count} 

`1 pizza box`

* **POS Entry**: [Cheese Pizza (description), Cheese Pizza (food included in POS), 0.00 (price)]

## Projections

### Conversion Rate

The percentage of barnyard customers who purchase a meal

### (Projected Attendance) * (Conversion Rate) = Projected Sales

`// Thursday 6/24: (150 projected guests) * (20% conversion rate) = 30 projected pizza sales`