## Page Overview

This page serves as a comprehensive guide to the utility functions contained within `includes -> class-rcn-utility.php`. Here, you'll find a detailed listing of all utility functions, complete with explanations of their usage, underlying logic, and implementation details.

As our PHP utility functions continue to expand, this file will evolve accordingly, ensuring you have access to the latest tools and functionalities.

## is_product_in_cart

**Function Description: Check Product in WooCommerce Cart**

The function accepts a product/variation ID and loops through the WooCommerce cart to determine if the product/variation exists. It returns a true status if the product/variation is found; otherwise, it returns a false status.

**Logic**

Although WooCommerce provides a built-in function `find_product_in_cart($product_cart_id)` to check for product existence in the cart, it's limited to simple products only. To address this limitation, we've developed a custom function. For more details, refer to [WooCommerce: Check if Product ID is in the Cart](https://www.businessbloomer.com/woocommerce-easily-check-product-id-cart/).

**Usage**

This method accepts a product/variation ID and returns an array containing `status` and `message` elements.

- If the function successfully retrieves the product cart status, the `status` is true.
- If the function fails to retrieve the product cart status, the `status` in the array is false. The `message` element contains the corresponding error message.

Refer to the source code for further insights.

## add_to_cart

**Function Description: Add Product/Variation to Cart with Specified Quantity**

The function accepts a product/variation ID and a specified quantity, adding them to the cart. It updates the quantity if the product is already in the cart. However, if the same quantity is already in the cart, the function does nothing.

**Logic**

This function utilizes the WooCommerce built-in `add_to_cart` function. Its construction aims to handle success and error messages more efficiently, especially for scenarios where the product is already in the cart, out of stock, or unavailable for addition.

**Usage**

This method accepts a product/variation ID and a quantity (default 1), returning an array with `status` and `message` elements.

- If the function successfully adds the product to the cart, the `status` is true.
- If the function fails to add the product to the cart, the `status` in the array is false. The `message` element contains the corresponding error message.

For further insights, refer to the source code.