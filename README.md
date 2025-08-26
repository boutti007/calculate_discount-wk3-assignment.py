README

Overview
This Python script demonstrates how to apply a discount to a product price using a function named `calculate_discount`. The script asks the user to enter the original price of an item and the discount percentage, then applies the discount only if it is 20% or higher.

Features

* Defines a reusable function `calculate_discount(price, discount_percent)`.
* Applies a discount only if the discount percentage is 20% or greater.
* Prompts the user for the original price and discount percentage.
* Prints the final price with or without discount.
* Handles invalid inputs gracefully.

Steps Performed

1. Define Function: `calculate_discount(price, discount_percent)`.

   * If `discount_percent >= 20`, it reduces the price.
   * Otherwise, it returns the original price.
2. Prompt Input: User enters the price and discount percentage.
3. Apply Discount: The function is called and the result is displayed.
4. Print Output: The script shows either the discounted price or the original price if the discount is less than 20%.

Example Runs
Case 1: Discount Applied
Enter the original price: 1000
Enter the discount percentage: 25
Final price after 25% discount: 750.0

Case 2: Discount Not Applied
Enter the original price: 1000
Enter the discount percentage: 10
No discount applied. Final price: 1000.0

Usage
Run the script using Python 3:
python script.py



Do you want me to also make the **same plain-text style README** for your earlier list-operations script?
