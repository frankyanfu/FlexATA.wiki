# Example of Implementing Parallel Information Constraints in FlexATA

This document illustrates how to create forms with parallel information using the FlexATA package. The goal is to ensure that the forms created provide balanced information across different theta points while adhering to specified constraints.

## Overview

In many assessment scenarios, it is crucial to maintain a certain level of information across various forms. This example demonstrates how to set up and solve a problem using the `FormBuilder` class, focusing on creating forms with parallel information.

## Example Code

```python
import pandas as pd
import numpy as np
from FlexATA.form_builder import FormBuilder
from FlexATA.utility import read_in_data

if __name__ == "__main__":
    # Read in the item pool data
    item_pool = read_in_data(data_name="pool").head(2000)

    sp = FormBuilder(minimize=True)
    sp.pool = item_pool

    sp.create_item_by_form_variables(
        number_of_forms=5,
        number_of_items_per_form=10
    )

    # Set item ID and IRT parameters
    sp.item_id_column = "ItemID"
    sp.irt_a_column = "IRT_a"
    sp.irt_b_column = "IRT_b"
    sp.irt_c_column = "IRT_c"

    # Add content constraints
    domain_column = "Domain"
    domain_values_range = {"Domain_A": [7, 7],
                           "Domain_B": [3, 3]}

    sp.add_content_constraints_by_column(
        column_name=domain_column,
        values_range=domain_values_range)

    # Specify difficulty levels
    difficulty_column = "Difficulty"
    difficulty_values_range = {"Easy": [3, 3],
                                "Medium": [4, 4],
                                "Hard": [3, 3]}

    sp.add_content_constraints_by_column(
        column_name=difficulty_column,
        values_range=difficulty_values_range)

    # Ensure items are used at most once per form
    sp.add_item_usage_constraints(
        min_usage=0,
        max_usage=1)

    # Add information constraints based on theta points
    # if as_objective is true, only the first value of each information target will be used.
    sp.add_information_based_on_theta_points(
        theta_points=[-0.6, -0.4, 0.2, 0.4],
        info_targets=[[2.7, 3], [4, 4.3], [4, 4.3], [2.7, 3]],
        as_objective=True)

    # Solve the problem
    sp.solve_problem(
        timeLimit=120,
        gapRel=0.01,
        gapAbs=0.01,
        msg=True,
        warmStart=False,
        solver="CBC")

    # Check if an optimal solution was found
    print("Optimal Solution Found: ", sp.status)

    # Process selected items and information sums
    items_selected = {}
    information_sum_form = {}
    for r in range(sp.number_of_forms):
        information_per_form_per_theta_point = [0 for _ in range(len(sp.theta_points))]
        item_combined = []
        for i in range(sp.pool_size):
            if sp.value(sp.items[i][r]) == 1:
                selected_item = item_pool.iloc[i]
                item_combined.append(selected_item)
                for k in range(len(sp.theta_points)):
                    information_per_form_per_theta_point[k] += sp.information_all[k][i]
        items_selected[r] = pd.concat(item_combined, axis=1).T
        information_sum_form[r] = information_per_form_per_theta_point

    # Validate information constraints
    delta_value = sp.value(sp.delta)
    for r in range(sp.number_of_forms):
        for k in range(len(sp.theta_points)):
            print(np.round(information_sum_form[r][k], 8) >= np.round(sp.info_targets[k][0] - delta_value, 8))
            print(np.round(information_sum_form[r][k], 8) <= np.round(sp.info_targets[k][0] + delta_value, 8))
```

## Explanation

1. **Initialization**: The item pool is read, and a `FormBuilder` instance is created.
2. **Form Variables**: The number of forms and items per form are defined.
3. **Constraints**: Content constraints for domains and difficulty levels are added.
4. **Information Target**: Information constraints based on specified theta points are implemented.
5. **Solving the Problem**: The problem is solved using the CBC solver, and the results are printed.
6. **Validation**: The selected items and their information sums are validated against the defined targets.

## Conclusion

This example demonstrates how to effectively implement build forms with parallel information using the FlexATA package. By following the steps outlined, users can ensure that their forms meet specific information requirements while adhering to various constraints.
