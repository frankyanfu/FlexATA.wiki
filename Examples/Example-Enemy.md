# Example of Implementing Enemy Constraints in FlexATA

This document provides a practical example of how to implement enemy constraints in form assembly using the FlexATA package. Enemy constraints ensure that certain items (or questions) do not appear together in the same form, which can be crucial for maintaining the integrity of assessments.

## Overview

In this example, we will demonstrate how to set up enemy constraints using the `FormBuilder` class from the FlexATA package. We will read in an item pool and a list of enemy pairs, then create forms while ensuring that enemy items are not included together.

## Prerequisites

Before running the example, ensure that you have the FlexATA package installed and that you have access to the necessary data files, including the item pool and enemy pairs.

## Example Code

```python
import pandas as pd
from FlexATA.form_builder import FormBuilder
from FlexATA.utility import read_in_data

if __name__ == '__main__':
    # Read in the item pool data
    item_pool = read_in_data(data_name="pool").head(2000)

    # Initialize the FormBuilder
    sp = FormBuilder()
    sp.pool = item_pool
    sp.number_of_forms = 20
    sp.number_of_items_per_form = 10
    sp.create_item_by_form_variables()
    sp.item_id_column = "ItemID"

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

    # Ensure the item is only used at most once in each form
    sp.add_item_usage_constraints(
        min_usage=0,
        max_usage=1)

    # Read enemy pairs data
    enemy_pairs = read_in_data(data_name="enemy")

    # Add enemy constraints to the problem
    sp.add_enemy_constraints(
        enemy_pairs=enemy_pairs,
        itemid_column="ItemID",
        enemyid_column="EnemyID"
    )

    # Solve the problem
    sp.solve_problem(
        timeLimit=60,  # 1 minute time limit
        gapRel=0.01,  # relative gap of 1%
        gapAbs=0.01,  # absolute gap of 1%
        msg=True,  # print the solver messages
        warmStart=False,  # do not use warm start
        solver="CBC")

    # Get the forms
    items_selected = {}
    for r in range(sp.number_of_forms):
        item_combined = []
        for i in range(sp.pool_size):
            if sp.value(sp.items[i][r]) == 1:
                selected_item = item_pool.iloc[i]
                item_combined.append(selected_item)
        items_selected[r] = pd.concat(item_combined, axis=1).T

    # Check for overlapping items across forms
    for r in range(sp.number_of_forms):
        for c in range(sp.number_of_forms):
            if r < c:
                selected_items_r = items_selected[r]["ItemID"].tolist()
                selected_items_c = items_selected[c]["ItemID"].tolist()
                common_items = set(selected_items_r) & set(selected_items_c)
                print(f"Common items between form {r} and form {c}: {common_items}")

    # Check for enemy pairs in the same form
    for r in range(sp.number_of_forms):
        selected_items = items_selected[r]["ItemID"].tolist()
        enemy_pairs_in_form = enemy_pairs[enemy_pairs["ItemID"].isin(selected_items) & enemy_pairs["EnemyID"].isin(selected_items)]
        print(f"Enemy pairs in form {r}: {enemy_pairs_in_form}")
```

## Explanation

1. **Initialization**: We start by importing necessary libraries and reading in the item pool and enemy pairs.
2. **FormBuilder Setup**: We create an instance of `FormBuilder`, set the number of forms and items per form, and define the item pool.
3. **Constraints**: We add content constraints based on domains and difficulty levels, ensuring that items are used appropriately.
4. **Enemy Constraints**: We read in enemy pairs and add constraints to ensure that enemy items do not appear together in the same form.
5. **Solving the Problem**: We call the `solve_problem` method to find an optimal solution while adhering to the defined constraints.
6. **Results**: Finally, we check for overlapping items across forms and report any enemy pairs found in the same form.

## Conclusion

This example illustrates how to effectively implement enemy constraints in form assembly using the FlexATA package. By following this guide, users can ensure that their assessments maintain the necessary integrity by avoiding the inclusion of conflicting items.