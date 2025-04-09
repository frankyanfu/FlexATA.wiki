# Example of Implementing Enemy Constraints in FlexATA

This document provides an example of how to use the FlexATA package to implement enemy constraints in form assembly. Enemy constraints ensure that certain items, identified as "enemies," do not appear together in the same form. This is particularly useful in scenarios where specific items may conflict with each other, such as in testing or assessment contexts.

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
        number_of_forms=20,
        number_of_items_per_form=10
    )
    sp.item_id_column = "ItemID"

    # Add content constraints to the problem
    domain_column = "Domain"
    domain_values_range = {"Domain_A": [7, 7],
                           "Domain_B": [3, 3]}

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
        timeLimit=60,  # 2 minutes time limit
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

    # Check if there are overlapping items across forms
    for r in range(sp.number_of_forms):
        for c in range(sp.number_of_forms):
            if r < c:
                selected_items_r = items_selected[r]["ItemID"].tolist()
                selected_items_c = items_selected[c]["ItemID"].tolist()
                common_items = set(selected_items_r) & set(selected_items_c)
                print(f"Common items between form {r} and form {c}: {common_items}")

    # Check if there are any enemy pairs in the same form
    for r in range(sp.number_of_forms):
        selected_items = items_selected[r]["ItemID"].tolist()
        enemy_pairs_in_form = enemy_pairs[enemy_pairs["ItemID"].isin(selected_items) & enemy_pairs["EnemyID"].isin(selected_items)]
        print(f"Enemy pairs in form {r}: {enemy_pairs_in_form}")
```

## Explanation

1. **Item Pool**: The item pool is read from a data source, and a `FormBuilder` instance is created.
2. **Form Creation**: The number of forms and items per form are specified.
3. **Content Constraints**: Domain and difficulty constraints are added to ensure that the forms meet specific content requirements.
4. **Enemy Constraints**: Enemy pairs are read from a data source, and constraints are added to ensure that enemy items do not appear together in the same form.
5. **Problem Solving**: The problem is solved using the specified solver, and the results are printed, including any overlapping items and enemy pairs in the forms.

This example demonstrates how to effectively manage item relationships in form assembly using the FlexATA package.