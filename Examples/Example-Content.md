# Example of Applying Content Constraints in FlexATA

This document provides practical examples of how to apply content constraints within the FlexATA package. Content constraints are essential for ensuring that the forms generated meet specific requirements related to the items included.

## Overview

Content constraints allow users to specify the number of items that should belong to certain categories or domains. This is particularly useful in educational assessments where specific content coverage is required.

## Example Code

Below is an example of how to set up content constraints using the FlexATA package:

```python
import pandas as pd
from FlexATA.form_builder import FormBuilder
from FlexATA.utility import read_in_data

if __name__ == "__main__":
    # Read in the item pool data
    item_pool = read_in_data(data_name="pool").head(2000)

    sp = FormBuilder()
    sp.pool = item_pool
    sp.number_of_forms = 5
    sp.number_of_items_per_form = 10
    sp.create_item_by_form_variables()

    # Add content constraints to the problem
    domain_column = "Domain"
    domain_values_range = {
        "Domain_A": [4, 4],
        "Domain_B": [6, 6]
    }

    # Add the domain constraints to the problem
    sp.add_content_constraints_by_column(
        column_name=domain_column,
        values_range=domain_values_range
    )

    # Specify the difficulty level for each form
    difficulty_column = "Difficulty"
    difficulty_values_range = {
        "Easy": [3, 3],
        "Medium": [4, 4],
        "Hard": [3, 3]
    }

    # Add the difficulty constraints for each form
    sp.add_content_constraints_by_column(
        column_name=difficulty_column,
        values_range=difficulty_values_range
    )

    # Solve the problem
    sp.solve_problem(
        timeLimit=60,
        gapRel=0.01,
        gapAbs=0.01,
        msg=True,
        warmStart=False,
        solver="CBC"
    )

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

1. **Item Pool**: The item pool is read from a data source, which contains metadata about the items.
2. **FormBuilder Initialization**: An instance of `FormBuilder` is created, and the item pool is assigned.
3. **Content Constraints**: Content constraints are added based on the specified domains and difficulty levels.
4. **Solving the Problem**: The problem is solved using the specified solver, and the status of the solution is printed.
5. **Results**: The selected items for each form are collected, and any overlapping items between forms are reported.

## Conclusion

This example illustrates how to effectively apply content constraints within the FlexATA package to ensure that the generated forms meet specific educational requirements. By adjusting the constraints, users can tailor the forms to their needs, ensuring a balanced representation of content.