# Example of Applying Content Constraints in FlexATA

This document provides an example of how to apply content constraints when assembling forms using the FlexATA package. Content constraints are essential for ensuring that the forms meet specific requirements regarding the items included, such as their domains and difficulty levels.

## Overview

In this example, we will demonstrate how to set up domain and difficulty constraints for forms created using the `FormBuilder` class. These constraints help control the composition of the forms to align with desired specifications.

## Example Code

```python
import pandas as pd
from FlexATA.form_builder import FormBuilder
from FlexATA.utility import read_in_data

if __name__ == '__main__':
    # Read in the item pool data
    item_pool = read_in_data(data_name="pool").head(2000)

    sp = FormBuilder()
    sp.pool = item_pool

    sp.create_item_by_form_variables(
        number_of_forms=5,
        number_of_items_per_form=10
    )

    # Add content constraints to the problem
    domain_column = "Domain"
    domain_values_range = {"Domain_A": [4, 4],
                           "Domain_B": [6, 6]}

    # Add the domain constraints to the problem
    sp.add_content_constraints_by_column(
        column_name=domain_column,
        values_range=domain_values_range)

    # Specify the difficulty level for each form
    difficulty_column = "Difficulty"
    difficulty_values_range = {"Easy": [3, 3],
                                "Medium": [4, 4],
                                "Hard": [3, 3]}

    # Add the difficulty constraints for each form
    sp.add_content_constraints_by_column(
        column_name=difficulty_column,
        values_range=difficulty_values_range)

    # Ensure the item is only used at most once in each form
    sp.add_item_usage_constraints(
        min_usage=0,
        max_usage=1)

    # Solve the problem
    sp.solve_problem(
        timeLimit=60,  # 1 minute time limit
        gapRel=0.01,  # relative gap of 1%
        gapAbs=0.01,  # absolute gap of 1%
        msg=True,  # print the solver messages
        warmStart=False,  # do not use warm start
        solver="CBC")

    # Check if there is an optimal solution found
    print("Status of the solution: ", sp.status)

    items_selected = {}
    for r in range(sp.number_of_forms):
        item_combined = []
        for i in range(sp.pool_size):
            if sp.value(sp.items[i][r]) == 1:
                selected_item = item_pool.iloc[i]
                item_combined.append(selected_item)
        items_selected[r] = pd.concat(item_combined, axis=1).T

    # Check if there are overlapping items across forms
    for r in range(sp.number_of_forms):
        for c in range(sp.number_of_forms):
            if r < c:
                selected_items_r = items_selected[r]["ItemID"].tolist()
                selected_items_c = items_selected[c]["ItemID"].tolist()
                common_items = set(selected_items_r) & set(selected_items_c)
                print(f"Common items between form {r} and form {c}: {common_items}")
```

## Explanation

1. **Item Pool**: The item pool is read from an external data source, which contains metadata about the items, including their domains and difficulty levels.

2. **Form Creation**: The `FormBuilder` class is used to create a specified number of forms, each containing a defined number of items.

3. **Content Constraints**:
   - **Domain Constraints**: The example sets constraints on the number of items from specific domains that must be included in each form.
   - **Difficulty Constraints**: Similar constraints are applied to ensure that each form contains a specified number of items of varying difficulty levels.

4. **Item Usage Constraints**: The code ensures that each item can only be used once per form.

5. **Problem Solving**: The problem is solved using a linear programming approach, and the status of the solution is printed.

6. **Results**: The selected items for each form are collected, and any overlapping items between forms are identified and printed.

## Conclusion

This example illustrates how to effectively apply content constraints in the FlexATA package to create forms that meet specific requirements. By utilizing the `FormBuilder` class and its associated methods, users can customize the assembly of forms to fit their needs.
