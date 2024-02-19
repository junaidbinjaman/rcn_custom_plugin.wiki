## Page Overview

This page serves as a comprehensive documentation of all functions built for the R-CON 2024 exhibitor package page. We provide detailed descriptions of our approach to building each function, along with the underlying logic behind our decisions. Additionally, we share the sources that inspired our approach.

The order of documentation follows the sequence of user interaction on the exhibitor package page. For example, users encounter the steps first, so we document the development of the step-switching functionality initially, followed by the table floor selection function, table listing, and so forth. 

This structured approach ensures that developers can easily understand the functionality of each feature and how they can rebuild a new function by copying the existing code, thus saving time and effort.

## Step-Changing Feature

**Functions Contributed to This Feature:**
- `rcn_vpCartInitializer`
- `rcn_vpPrevNextButtonHandler`
- `rcn_vpStepSwitchHandler`

**rcn_vpCartInitializer:**
We've designed three top-level functions to manage the exhibitor package functionality. Among these, `rcn_vpCartInitializer` is vital. This function, triggered upon user landing on the exhibitor package page, coordinates the execution of `rcn_vpPrevNextButtonHandler` function and other necessary functions.

**rcn_vpPrevNextButtonHandler:**
This function, receiving a jQuery selector and a flag (`prev`, `next`), is crucial for initializing the active step number in the browser's local storage based on the provided flag. It calculates the total number of steps, starting from 0, to ensure proper functionality. Afterward, it calls the `rcn_vpStepSwitchHandler` function.

**rcn_vpStepSwitchHandler:**
Accepting a jQuery selector and the total number of steps as parameters, this function dynamically manages the visibility of navigation buttons (`rcn_vps-prev-button`, `rcn_vps-next-button`, `rcn_vps-checkout-button`) based on the active step number. Additionally, it ensures the visibility of the active step while hiding the rest. Moreover, it adds a click event listener to the step circle indicators (`rcn-vp-step-1-indicator`, `rcn-vp-step-2-indicator`, etc.) to enable smooth navigation between steps.

## Floor Changing Feature

**Functions Contributed to This Feature:**
- `rcn_vpTableFloorHandler`
- `rcn_floorSelectionHandler`
- `rcn_vpTableListingHandler`
- `rcn_vpTableLocationIndicatorHandler`

**rcn_vpTableFloorHandler:**
Among the top-level functions managing the exhibitor package functionality, `rcn_vpTableFloorHandler` plays a crucial role. Triggered upon user landing on the exhibitor package page, it coordinates the execution of `rcn_floorSelectionHandler` function and other necessary functions.

**rcn_floorSelectionHandler:**
This function, taking a jQuery selector as input, retrieves the active floor number. It contains an array of objects representing tables grouped by floor, with each object containing a table number and ID (variation ID). For WooCommerce variable products, each variation represents a table with its title indicating the table number.

After retrieving the floor's table list, the function toggles the floor plan image based on the selected floor. To display elements only for a specific floor, add the class `rcn-vp-floor-1` (change the number for different floors).

Subsequently, the function calls `rcn_vpTableListingHandler`, passing the table list for the selected floor and the parent product ID.

**rcn_vpTableListingHandler:**
Refer to the [table listing feature](#) for documentation on `rcn_vpTableListingHandler`.

**rcn_vpTableLocationIndicatorHandler:**
Refer to the [table listing feature](#) for documentation on `rcn_vpTableLocationIndicatorHandler`.

## Table listing feature

**Functions Contributed to This Feature:**
- `rcn_vpTableListingHandler`
- `rcn_tableAvailabilityHandler`
- `rcn_handleClickOnLi`
- `rcn_vpTableLocationIndicatorHandler`
- `rcn_tableActionHandler`
- `rcn_vpCartVisualInteraction`
- `rcn_addProductToCart`

**rcn_vpTableListingHandler**
The function accepts the jQuery selector and an array of object that contains list of all the table for the selected floor.


