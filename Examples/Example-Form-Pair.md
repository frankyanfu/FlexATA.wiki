# Example of Using Form Pair Functionality in FlexATA

This document provides a practical example of how to utilize the Form Pair functionality within the FlexATA package. The Form Pair feature allows users to create multiple forms while managing constraints related to item overlap between forms.

## Setup

To begin, ensure that you have the FlexATA package installed and that you have access to the item pool data. The following example demonstrates how to set up the FormBuilder and define the necessary parameters and constraints.

### Code Example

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
    sp.number_of_forms = 3
    sp.number_of_items_per_form = 10
    sp.create_item_by_form_variables()

    # Add content constraints to the problem
    domain_column = "Domain"
    domain_values_range = {"Domain_A": [7, 7],
                           "Domain_B": [3, 3]}

    sp.add_content_constraints_by_column(
        column_name=domain_column,
        values_range=domain_values_range)

    # Specify the difficulty level for each form
    difficulty_column = "Difficulty"
    difficulty_values_range = {"Easy": [3, 3],
                                "Medium": [4, 4],
                                "Hard": [3, 3]}

    sp.add_content_constraints_by_column(
        column_name=difficulty_column,
        values_range=difficulty_values_range)

    # Ensure items are only used at most once in each form
    sp.add_item_usage_constraints(min_usage=0, max_usage=1)

    # Add information constraints based on theta points
    sp.add_information_based_on_theta_points(
        theta_points=[-0.6, -0.4, 0.2, 0.4],
        info_targets=[2.7, 4, 4, 2.7])

    # Add form pair constraints
    sp.add_form_pair_constraints(min_overlap_prop=0.2, max_overlap_prop=0.2)

    # Solve the problem
    sp.solve_problem(timeLimit=240, gapRel=0.01, gapAbs=0.01, msg=True, warmStart=False, solver="CBC")

    # Check if an optimal solution was found
    print("Optimal solution found: ", sp.status)

    # Retrieve and display selected items for each form
    items_selected = {}
    for r in range(sp.number_of_forms):
        item_combined = []
        for i in range(sp.pool_size):
            if sp.value(sp.items[i][r]) == 1:
                selected_item = item_pool.iloc[i]
                item_combined.append(selected_item)
        items_selected[r] = pd.concat(item_combined, axis=1).T

    # Check for common items between forms
    for r in range(sp.number_of_forms):
        for c in range(sp.number_of_forms):
            if r < c:
                selected_items_r = items_selected[r]["ItemID"].tolist()
                selected_items_c = items_selected[c]["ItemID"].tolist()
                common_items = set(selected_items_r) & set(selected_items_c)
                print(f"Common items between form {r} and form {c}: {len(common_items)}")
```

## Expected Outcomes

After running the above code, you should see the following outcomes:

1. An optimal solution status indicating whether the constraints were satisfied.
2. A list of selected items for each form.
3. Information about the number of common items between each pair of forms, ensuring that the overlap constraints are respected.

## Conclusion

This example illustrates how to effectively use the Form Pair functionality in the FlexATA package to create multiple forms while managing constraints related to item overlap. Adjust the parameters and constraints as needed to fit your specific requirements.