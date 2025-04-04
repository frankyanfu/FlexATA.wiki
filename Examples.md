# Examples of Using the Form Assembly Package

This document provides practical examples of how to use the Form Assembly package. Each example demonstrates a specific use case, showcasing the functionality of the package.

## Example 1: Basic Form Assembly

This example demonstrates how to create a basic form assembly problem using the package.

```python
import pandas as pd
from build_forms.form_assembly import form_assembly

# Load item data
item_data = pd.read_excel("path_to_your_item_data.xlsx")
enemy_pairs = pd.read_excel("path_to_your_enemy_pairs.xlsx")

# Create a form assembly problem
sp = form_assembly(minimize=True)
sp.pool = item_data.head(2000)
sp.number_of_forms = 2
sp.number_of_items_per_form = 10

# Define item ID and IRT parameters
sp.item_id_column = "ItemID"
sp.irt_a_column = "IRT_a"
sp.irt_b_column = "IRT_b"
sp.irt_c_column = "IRT_c"

# Add information constraints
sp.add_information_based_on_theta_points(
    theta_points=[-0.6, -0.4, 0.2, 0.4],
    info_targets=[2.7, 4, 4, 2.7]
)

# Add content constraints
domain_column = "Domain"
domain_values_range = {"Domain_A": [7, 7], "Domain_B": [3, 3]}
sp.add_content_constraints_by_column(column_name=domain_column, values_range=domain_values_range)

# Add enemy constraints
sp.add_enemy_constraints(enemy_pairs=enemy_pairs, itemid_column="ItemID", enemyid_column="EnemyID")

# Solve the problem
sp.add_objective()
sp.solve_problem(timeLimit=60, gapRel=0.001, gapAbs=0.001, msg=True, warmStart=False, solver="CBC")

# Display selected items
for r in range(sp.number_of_forms):
    for i in range(sp.pool_size):
        if sp.value(sp.items[i][r]) == 1:
            selected_item = item_data.iloc[i]
            print(f"Form {r}: Item {selected_item.ItemID} selected.")
```

## Example 2: Adding Custom Constraints

In this example, we will add custom constraints to control the usage of items across forms.

```python
# Continuing from the previous example...

# Add item usage constraints
sp.add_item_usage_constraints(min_usage=0, max_usage=2)

# Solve the problem again with the new constraints
sp.solve_problem(timeLimit=60, gapRel=0.001, gapAbs=0.001, msg=True, warmStart=False, solver="CBC")

# Display selected items after applying usage constraints
for r in range(sp.number_of_forms):
    for i in range(sp.pool_size):
        if sp.value(sp.items[i][r]) == 1:
            selected_item = item_data.iloc[i]
            print(f"Form {r}: Item {selected_item.ItemID} selected after applying usage constraints.")
```

## Example 3: Form Pair Constraints

This example demonstrates how to add constraints for overlapping items between forms.

```python
# Continuing from the previous example...

# Add form pair constraints
sp.add_form_pair_constraints(min_overlap_prop=0.2, max_overlap_prop=0.2)

# Solve the problem with form pair constraints
sp.solve_problem(timeLimit=60, gapRel=0.001, gapAbs=0.001, msg=True, warmStart=False, solver="CBC")

# Display selected items after applying form pair constraints
for r in range(sp.number_of_forms):
    for i in range(sp.pool_size):
        if sp.value(sp.items[i][r]) == 1:
            selected_item = item_data.iloc[i]
            print(f"Form {r}: Item {selected_item.ItemID} selected with form pair constraints.")
```

## Conclusion

These examples illustrate the basic usage of the Form Assembly package, including how to set up a problem, add constraints, and solve it. For more advanced usage and detailed API documentation, please refer to the [API Reference](API-Reference.md) page.