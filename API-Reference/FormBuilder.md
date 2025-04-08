# FormBuilder Class Documentation

The `FormBuilder` class is a core component of the FlexATA package, designed to facilitate the assembly of forms from a pool of items while adhering to various constraints and objectives. This document provides an overview of the class, its properties, methods, and usage examples.

## Overview

The `FormBuilder` class allows users to define and solve linear programming problems related to form assembly. It supports a variety of constraints, including content constraints, information constraints, enemy constraints, set constraints, and item usage constraints.

## Properties

- **number_of_items_per_form**: (int) The number of items to include in each form.
- **number_of_forms**: (int) The total number of forms to be created.
- **pool_size**: (int) The size of the item pool.
- **items**: (LpVariable) Binary decision variables representing item-by-form assignments.
- **delta**: (LpVariable) Continuous variable for deviation in constraints.
- **sets**: (LpVariable) Binary decision variables representing set-by-form assignments.
- **form_pair**: (LpVariable) Binary decision variables for form pair overlaps.
- **pool**: (DataFrame) The item pool containing metadata about items.
- **item_id_column**: (str) The name of the column containing item IDs in the pool.
- **set_id_column**: (str) The name of the column containing set IDs in the pool.
- **irt_a_column**: (str) The name of the column containing the IRT 'a' parameter in the pool.
- **irt_b_column**: (str) The name of the column containing the IRT 'b' parameter in the pool.
- **irt_c_column**: (str) The name of the column containing the IRT 'c' parameter in the pool.
- **theta_points**: (list) A list of theta points for information constraints.
- **info_targets**: (list) A list of information targets corresponding to the theta points.
- **information_all**: (list) A list of information values for all items at different theta points.

## Methods

### create_item_by_form_variables()
Creates binary decision variables for item-by-form assignments.

### create_set_by_form_variables(number_of_sets)
Creates binary decision variables for set-by-form assignments.

### create_delta_variables()
Creates a continuous variable for deviation in constraints.

### create_form_pair_variables(form_pairs)
Creates binary decision variables for form pair overlaps.

### add_information_based_on_theta_points(theta_points, info_targets)
Adds information constraints based on specified theta points and targets.

### add_information_constraints(information, target, name)
Adds information constraints for a specific theta point.

### add_content_constraints(constraints, target, direction, name)
Adds content constraints for a specific form.

### add_enemy_constraints(enemy_pairs, itemid_column, enemyid_column)
Adds constraints to ensure that enemy items do not appear together in the same form.

### add_set_constraints(set_id_column, number_of_items_per_set)
Adds constraints to ensure the number of items in a set is consistent across forms.

### add_content_constraints_by_column(column_name, values_range)
Adds content constraints based on a specified column in the item pool.

### add_item_usage_constraints(min_usage, max_usage)
Adds constraints to control the minimum and maximum usage of items across forms.

### create_form_pairs()
Creates all possible pairs of forms for overlap constraints.

### add_form_pair_constraints(min_overlap_prop, max_overlap_prop)
Adds constraints to control the overlap between pairs of forms.

### add_objective()
Adds the objective function to minimize the deviation (delta).

### solve_problem(timeLimit, gapRel, gapAbs, msg, warmStart, solver)
Solves the linear programming problem using the specified solver.

### write_problem(full_file_path)
Writes the linear programming problem to a specified file.

## Usage Example

```python
from FlexATA.form_builder import FormBuilder
from FlexATA.utility import read_in_data

# Initialize the FormBuilder
sp = FormBuilder()
item_pool = read_in_data(data_name="pool").head(1000)
sp.pool = item_pool
sp.number_of_forms = 3
sp.number_of_items_per_form = 10

# Create item variables
sp.create_item_by_form_variables()

# Add content constraints
domain_column = "Domain"
domain_values_range = {"Domain_A": [4, 4], "Domain_B": [6, 6]}
sp.add_content_constraints_by_column(column_name=domain_column, values_range=domain_values_range)

# Solve the problem
sp.solve_problem(timeLimit=240, gapRel=0.01, gapAbs=0.01, msg=True, warmStart=False, solver="CBC")
```

This example demonstrates how to initialize the `FormBuilder`, set up the item pool, define constraints, and solve the form assembly problem.