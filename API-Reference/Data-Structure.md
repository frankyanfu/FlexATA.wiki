# Data Structures in FlexATA

The FlexATA package utilizes several key data structures to manage and manipulate the information related to form assembly. This document outlines these data structures, their purposes, and how they are utilized within the package.

## 1. Item Pool

The **Item Pool** is a central data structure that contains all the items available for form assembly. Each item in the pool is represented as a row in a DataFrame, with various attributes such as:

- **ItemID**: A unique identifier for each item.
- **Domain**: The content area or category to which the item belongs.
- **Difficulty**: The difficulty level of the item (e.g., Easy, Medium, Hard).
- **IRT Parameters**: Parameters used in Item Response Theory (IRT), including:
  - **IRT_a**: Discrimination parameter.
  - **IRT_b**: Difficulty parameter.
  - **IRT_c**: Guessing parameter.

### Example Structure

| ItemID | Domain   | Difficulty | IRT_a | IRT_b | IRT_c |
|--------|----------|------------|-------|-------|-------|
| 1      | Domain_A | Easy       | 0.5   | 1.0   | 0.2   |
| 2      | Domain_B | Medium     | 1.2   | 0.5   | 0.1   |

## 2. Constraints

FlexATA employs various constraints to ensure that the forms generated meet specific requirements. These constraints are typically represented as dictionaries or lists, including:

- **Content Constraints**: Define the required number of items from each domain or difficulty level.
- **Item Usage Constraints**: Specify how many times an item can be used across forms.
- **Set Constraints**: Ensure that a certain number of items from predefined sets are included in each form.
- **Enemy Constraints**: Prevent specific pairs of items (enemies) from appearing in the same form.

### Example Structure

```python
domain_values_range = {
    "Domain_A": [4, 4],
    "Domain_B": [6, 6]
}

difficulty_values_range = {
    "Easy": [3, 3],
    "Medium": [4, 4],
    "Hard": [3, 3]
}
```

## 3. Form Variables

The **Form Variables** are binary decision variables that indicate whether a specific item is included in a particular form. These variables are created dynamically based on the number of forms and items per form.

### Example Structure

```python
items = LpVariable.dicts("item", (range(pool_size), range(number_of_forms)), cat='Binary')
```

## 4. Information Metrics

FlexATA calculates information metrics for each form based on the items selected and their IRT parameters. This information is used to ensure that the forms meet the desired information targets at specified theta points.

### Example Structure

```python
information_all = [[fisher_info(a, b, c, theta) for a, b, c in zip(irt_a, irt_b, irt_c)] for theta in theta_points]
```

## Conclusion

Understanding these data structures is crucial for effectively utilizing the FlexATA package. They form the backbone of the form assembly process, enabling users to create customized assessments that meet specific educational and measurement goals.