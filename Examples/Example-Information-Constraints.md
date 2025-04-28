# Example of Applying Information Constraints in FlexATA

This document provides a detailed explanation of how to apply information constraints when assembling forms using the FlexATA package. Information constraints are essential for ensuring that the forms created meet specific informational requirements based on the item pool.

## Overview

In the context of form assembly, information constraints allow you to specify the desired amount of information that each form should provide at various theta points. This is particularly useful in educational assessments where you want to ensure that the forms are balanced in terms of the information they provide across different levels of ability.

## Example Code

Below is an example of how to implement information constraints using the `FormBuilder` class from the FlexATA package.

```python
import pandas as pd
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

    # Specify the column for item ID
    sp.item_id_column = "ItemID"
    # Specify the IRT parameters
    sp.irt_a_column = "IRT_a"
    sp.irt_b_column = "IRT_b"
    sp.irt_c_column = "IRT_c"

    # Add content constraints
    domain_column = "Domain"
    domain_values_range = {
        "Domain_A": [7, 7], 
        "Domain_B": [3, 3]}
    sp.add_content_constraints_by_column(
        column_name=domain_column, 
        values_range=domain_values_range)

    # Specify difficulty levels
    difficulty_column = "Difficulty"
    difficulty_values_range = {
        "Easy": [3, 3], 
        "Medium": [4, 4],
        "Hard": [3, 3]}
    sp.add_content_constraints_by_column(
        column_name=difficulty_column, 
        values_range=difficulty_values_range)

    # Item usage constraints
    sp.add_item_usage_constraints(
        min_usage=0, 
        max_usage=1)

    # Add information constraints for four different theta points
    # info target ranges (min and max) for each theta points are needed
    # as_objective needs to be set False
    sp.add_information_based_on_theta_points(
        theta_points=[
            -0.6,
            -0.4,
            0.2,
            0.4],
        info_targets=[
            [2.5, 3], 
            [3.5, 4.3], 
            [3.5, 4.3], 
            [2.5, 3]],
        as_objective=False
    )

    # Solve the problem
    sp.solve_problem(
        timeLimit=120,
        gapRel=0.01,
        gapAbs=0.01,
        msg=True,
        warmStart=False,
        solver="CBC"
    )

    # Check for optimal solution
    print("Optimal Solution Found: ", sp.status)

    # Analyze selected items and information sums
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
            print(np.round(information_sum_form[r][k], 8) <= np.round(sp.info_targets[k][1] + delta_value, 8))
```

## Explanation of the Code

1. **Initialization**: The item pool is read, and a `FormBuilder` instance is created.
2. **Form Creation**: The number of forms and items per form are specified.
3. **Content Constraints**: Domain and difficulty constraints are added to ensure that the forms meet specific content requirements.
4. **Information Constraints**: Information constraints are defined based on specified theta points and target information ranges.
5. **Problem Solving**: The linear programming problem is solved using the specified solver.
6. **Validation**: After solving, the selected items and their corresponding information sums are analyzed to ensure they meet the defined constraints.

## Conclusion

Applying information constraints in the FlexATA package allows for the creation of balanced and informative assessment forms. This example illustrates how to set up and validate these constraints effectively. For further details, refer to the API documentation and other examples in this wiki.