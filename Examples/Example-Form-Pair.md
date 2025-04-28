# Example of Form Pair Usage in FlexATA

This document provides an example of how to use the `FormBuilder` class from the FlexATA package to create forms with specific constraints and objectives. The example demonstrates the process of assembling forms while considering content constraints, item usage, and information targets.

## Overview

The `FormBuilder` class allows users to define and solve linear programming problems for form assembly. In this example, we will create three forms, each containing ten items, while applying various constraints related to content and information.

## Example Code

```python
import pandas as pd
import numpy as np
from FlexATA.form_builder import FormBuilder
from FlexATA.utility import read_in_data

if __name__ == "__main__":
    # Read in the item pool data
    item_pool = read_in_data(data_name="pool").head(1000)

    sp = FormBuilder()
    sp.pool = item_pool

    # Create item variables for forms
    sp.create_item_by_form_variables(
        number_of_forms=3,
        number_of_items_per_form=10
    )

    # Set item ID and IRT parameters
    sp.item_id_column = "ItemID"
    sp.irt_a_column = "IRT_a"
    sp.irt_b_column = "IRT_b"
    sp.irt_c_column = "IRT_c"

    # Add content constraints
    domain_column = "Domain"
    domain_values_range = {
        "Domain_A": [7, 7],
        "Domain_B": [3, 3]
    }

    sp.add_content_constraints_by_column(
        column_name=domain_column,
        values_range=domain_values_range
    )

    # Specify difficulty levels for each form
    difficulty_column = "Difficulty"
    difficulty_values_range = {
        "Easy": [3, 3],
        "Medium": [4, 4],
        "Hard": [3, 3]
    }

    sp.add_content_constraints_by_column(
        column_name=difficulty_column,
        values_range=difficulty_values_range
    )

    # Ensure items are used at most once in each form
    sp.add_item_usage_constraints(
        min_usage=0,
        max_usage=1
    )

    # Add information constraints based on theta points
    sp.add_information_based_on_theta_points(
        theta_points=[
            -0.6, 
            -0.4, 
            0.2, 
            0.4],
        info_targets=[
            [2.7, 3],
            [4, 4.3],
            [4, 4.3],
            [2.7, 3]
        ],
        as_objective=True
    )

    # Add form pair constraints
    sp.add_form_pair_constraints(
        min_overlap_prop=0.2,
        max_overlap_prop=0.2
    )

    # Solve the problem
    sp.solve_problem(
        timeLimit=240,  # 2 minutes time limit
        gapRel=0.01,    # relative gap of 1%
        gapAbs=0.01,    # absolute gap of 1%
        msg=True,       # print the solver messages
        warmStart=False, # do not use warm start
        solver="CBC"
    )

    # Check if an optimal solution was found
    print("Optimal solution found: ", sp.status)

    # Collect and display selected items for each form
    items_selected = {}
    for r in range(sp.number_of_forms):
        item_combined = []
        for i in range(sp.pool_size):
            if sp.value(sp.items[i][r]) == 1:
                selected_item = item_pool.iloc[i]
                item_combined.append(selected_item)
        items_selected[r] = pd.concat(item_combined, axis=1).T

    # Display selected items
    for r in range(sp.number_of_forms):
        print(f"Items selected for form {r}:")
        print(items_selected[r])
```

## Explanation of Key Components

- **Item Pool**: The item pool is read from an external data source and contains metadata for each item, including its ID and IRT parameters.
- **Form Creation**: The `create_item_by_form_variables` method initializes the decision variables for the specified number of forms and items.
- **Constraints**: Various constraints are added to ensure that the forms meet specific content and information requirements.
- **Solving the Problem**: The `solve_problem` method is called to find an optimal solution based on the defined constraints and objectives.

## Conclusion

This example illustrates how to effectively use the `FormBuilder` class to create forms with specific constraints in the FlexATA package. By following this structure, users can adapt the code to fit their own requirements and explore the capabilities of the FlexATA package further.
