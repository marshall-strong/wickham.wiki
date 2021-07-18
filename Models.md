# MODELS

- PreparedFood

  - Has 1 or more Recipes

  - Has 1 or more Paper/Plastic Products used when making/serving

  - Belongs to 1 or more POSEntries

- Recipe (each PreparedFood instance has 1 Recipe. The Recipe lists the Ingredients (quantity needed of each), the quantity of PreparedFood made by the recipe, and a DirectionsArray to follow when making the PreparedFood)

- Ingredient (each PreparedFood instance has 1 or more Ingredients. Ingredients can be Product instances (Food Products) or other PreparedFood instances)

- Product (Food Products, Paper/Plastic Products, Cleaning Products...)

- POSEntry 

- Vendor 

- Invoice (can maybe include Quotes...)


