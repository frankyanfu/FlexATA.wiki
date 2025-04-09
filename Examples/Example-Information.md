# Example of Using Information Constraints in FlexATA

This document provides an example of how to utilize the information constraints feature of the FlexATA package. Information constraints are essential for ensuring that the forms created meet specific informational requirements based on the item parameters.

## Overview

In this example, we will demonstrate how to set up a form assembly problem using the `FormBuilder` class, focusing on the information constraints based on theta points. We will define the item pool, specify the number of forms and items per form, and add the necessary constraints.

## Code Example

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

    # create delta variable
    sp.create_delta_variables()
    sp.item_id_column = "ItemID"
    sp.irt_a_column="IRT_a"
    sp.irt_b_column="IRT_b"
    sp.irt_c_column="IRT_c"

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

    # Ensure items are only used once in each form
    sp.add_item_usage_constraints(min_usage=0, max_usage=1)

    # Add information constraints based on theta points
    sp.add_information_based_on_theta_points(
        theta_points=[-0.6, -0.4, 0.2, 0.4],
        info_targets=[2.7, 4, 4, 2.7])

    # add delta as objective
    sp.add_delta_as_objective()
    
    # Solve the problem
    sp.solve_problem(
        timeLimit=60,
        gapRel=0.01,
        gapAbs=0.01,
        msg=True,
        warmStart=False,
        solver="CBC")

    # Check if an optimal solution was found
    if sp.status == "Optimal":
        print("Optimal solution found!")
    else:
        print("No optimal solution found.")
```

## Explanation

1. **Initialization**: We start by importing the necessary libraries and reading in the item pool data.
2. **FormBuilder Setup**: We create an instance of the `FormBuilder`, set the number of forms and items per form, and create the item variables.
3. **Content Constraints**: We add content constraints based on the domain and difficulty levels.
4. **Item Usage Constraints**: We ensure that each item can only be used once across all forms.
5. **Information Constraints**: We specify the theta points and the corresponding information targets to ensure that the forms meet the desired informational requirements.
6. **Solving the Problem**: Finally, we solve the problem and check if an optimal solution was found.

## Conclusion

This example illustrates how to effectively use information constraints within the FlexATA package to create forms that meet specific informational criteria. By following this structure, users can adapt the code to fit their own item pools and requirements.