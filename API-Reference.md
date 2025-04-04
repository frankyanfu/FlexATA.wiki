# API Reference

## Overview

The `form_assembly` package provides a set of tools for assembling forms from a pool of items using linear programming. This document serves as a reference for the classes, methods, and properties available in the package.

## Class: `form_assembly`

### Description
The `form_assembly` class is designed to define and solve a linear programming problem for form assembly. It handles various constraints and objectives related to assembling forms from a pool of items.

### Attributes

- **number_of_items_per_form** (int): Number of items per form.
- **number_of_forms** (int): Number of forms to be created.
- **pool_size** (int): Size of the item pool.
- **items** (LpVariable): Binary decision variables representing item-by-form assignments.
- **delta** (LpVariable): Continuous variable for deviation in constraints.
- **sets** (LpVariable): Binary decision variables representing set-by-form assignments.
- **form_pair** (LpVariable): Binary decision variables for form pair overlaps.
- **pool** (DataFrame): The item pool containing item metadata.
- **item_id_column** (str): Column name for item IDs in the pool.
- **set_id_column** (str): Column name for set IDs in the pool.
- **irt_a_column** (str): Column name for IRT 'a' parameter in the pool.
- **irt_b_column** (str): Column name for IRT 'b' parameter in the pool.
- **irt_c_column** (str): Column name for IRT 'c' parameter in the pool.
- **theta_points** (list): List of theta points for information constraints.
- **info_targets** (list): List of information targets corresponding to theta points.
- **information_all** (list): List of information values for all items at different theta points.

### Methods

- **create_item_by_form_variables()**: Creates binary decision variables for item-by-form assignments.
- **create_set_by_form_variables(number_of_sets)**: Creates binary decision variables for set-by-form assignments.
- **create_delta_variables()**: Creates a continuous variable for deviation in constraints.
- **create_form_pair_variables(form_pairs)**: Creates binary decision variables for form pair overlaps.
- **add_information_based_on_theta_points(theta_points, info_targets)**: Adds information constraints based on theta points.
- **add_information_constraints(information, target, name)**: Adds information constraints for a specific theta point.
- **add_content_constraints(constraints, target, direction, name)**: Adds content constraints for a specific form.
- **add_enemy_constraints(enemy_pairs, itemid_column, enemyid_column)**: Adds constraints to ensure enemy items do not appear together.
- **add_set_constraints(set_id_column, number_of_items_per_set)**: Adds constraints to ensure the number of items in a set is consistent.
- **add_content_constraints_by_column(column_name, values_range)**: Adds content constraints based on a column in the pool.
- **add_item_usage_constraints(min_usage, max_usage)**: Adds constraints to control the minimum and maximum usage of items across forms.
- **create_form_pairs()**: Creates all possible pairs of forms for overlap constraints.
- **add_form_pair_constraints(min_overlap_prop, max_overlap_prop)**: Adds constraints to control the overlap between form pairs.
- **add_objective()**: Adds the objective function to minimize the deviation (delta).
- **solve_problem(timeLimit, gapRel, gapAbs, msg, warmStart, solver)**: Solves the linear programming problem using the specified solver.
- **write_problem(full_file_path)**: Writes the linear programming problem to a file.

### Usage Example

```python
# Create a problem instance
sp = form_assembly(minimize=True)

# Set up the pool and parameters
sp.pool = item_data.head(2000)
sp.number_of_forms = 2
sp.number_of_items_per_form = 10

# Create variables and constraints
sp.create_item_by_form_variables()
sp.create_delta_variables()
sp.item_id_column = "ItemID"
sp.irt_a_column = "IRT_a"
sp.irt_b_column = "IRT_b"
sp.irt_c_column = "IRT_c"

# Add constraints and solve the problem
sp.add_information_based_on_theta_points(theta_points=[-0.6, -0.4, 0.2, 0.4], info_targets=[2.7, 4, 4, 2.7])
sp.add_content_constraints_by_column(column_name="Domain", values_range={"Domain_A": [7, 7], "Domain_B": [3, 3]})
sp.solve_problem(timeLimit=60, gapRel=0.001, gapAbs=0.001, msg=True, warmStart=False, solver="CBC")
```

## Conclusion

This API reference provides a comprehensive overview of the `form_assembly` package. For further details on installation and usage, please refer to the [Getting Started](Getting-Started.md) and [Examples](Examples.md) pages.