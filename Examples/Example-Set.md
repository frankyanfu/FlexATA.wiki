# Example of Using Set Constraints in FlexATA

This document provides an example of how to implement set constraints using the FlexATA package. Set constraints are useful for ensuring that a specific number of items from defined sets are included in each form during the assembly process.

## Overview

In this example, we will demonstrate how to set up a form assembly problem with set constraints. We will define the item pool, specify the number of forms and items per form, and apply the set constraints to ensure that a certain number of items from each set are included in the forms.

## Code Example

```python
import pandas as pd
from FlexATA.form_builder import FormBuilder
from FlexATA.utility import read_in_data

if __name__ == "__main__":
    # Read in the item pool data
    item_pool = read_in_data(data_name="pool").head(4000)

    sp = FormBuilder()
    sp.pool = item_pool
    sp.number_of_forms = 5
    sp.number_of_items_per_form = 10
    sp.create_item_by_form_variables()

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

    # Add set constraints
    sp.add_set_constraints(
        set_id_column="SetID",
        number_of_items_per_set=3)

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

    # Validate the sets within each form
    for r in range(sp.number_of_forms):
        set_count = items_selected[r].groupby("SetID").count()
        for set_id in set_count.index:
            print(f"Form {r}: SetID: {set_id}, Item Count: {set_count.loc[set_id]['ItemID']}")
```

## Explanation

1. **Item Pool**: The item pool is read from a data source, and the first 4000 items are selected for use.
2. **FormBuilder Initialization**: An instance of `FormBuilder` is created, and the number of forms and items per form are specified.
3. **Content Constraints**: Domain and difficulty constraints are added to ensure that the forms meet specific content requirements.
4. **Set Constraints**: The `add_set_constraints` method is used to enforce that a specific number of items from each set are included in the forms.
5. **Problem Solving**: The problem is solved using the specified solver, and the status of the solution is printed.
6. **Results**: The selected items for each form are displayed, along with checks for overlapping items and set constraints.

## Conclusion

This example illustrates how to effectively use set constraints in the FlexATA package to control the composition of forms during assembly. By applying these constraints, users can ensure that their forms meet specific requirements related to item sets.