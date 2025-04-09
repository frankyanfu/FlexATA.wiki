# Utility Functions in FlexATA

The `utility.py` module in the FlexATA package provides essential utility functions that support the core functionalities of the package. Below are the key functions available in this module:

## Functions

### `threepl(a, b, c, th, D=1.702)`

Calculates the Three-Parameter Logistic (3PL) model probability for a given item based on its IRT parameters and a specified theta value.

#### Parameters:

- **a** (float): IRT a-parameter (discrimination).
- **b** (float): IRT b-parameter (difficulty).
- **c** (float): IRT c-parameter (guessing).
- **th** (float): The theta value (ability level).
- **D** (float, optional): Scaling factor, default is 1.702.

#### Returns:

- **float**: The probability of a correct response.

---

### `fisher_info(a, b, c, th, D=1.702)`

Calculates the Fisher information of an item based on its IRT parameters and a specified theta value.

#### Parameters:

- **a** (float): IRT a-parameter (discrimination).
- **b** (float): IRT b-parameter (difficulty).
- **c** (float): IRT c-parameter (guessing).
- **th** (float): The theta value (ability level).
- **D** (float, optional): Scaling factor, default is 1.702.

#### Returns:

- **float**: The Fisher information value.

---

### `read_in_data(data_name)`

Reads in data from Excel files based on the specified data name.

#### Parameters:

- **data_name** (str): The name of the data to read. Must be either "pool" or "enemy".

#### Returns:

- **DataFrame**: A pandas DataFrame containing the data read from the specified Excel file.

#### Raises:

- **ValueError**: If `data_name` is not "pool" or "enemy".

---

## Usage Example

```python
from FlexATA.utility import threepl, fisher_info, read_in_data

# Example usage of threepl function
probability = threepl(a=1.0, b=0.5, c=0.2, th=0.3)

# Example usage of fisher_info function
info = fisher_info(a=1.0, b=0.5, c=0.2, th=0.3)

# Example usage of read_in_data function
item_pool = read_in_data(data_name="pool")
```

This documentation provides a concise overview of the utility functions available in the FlexATA package, enabling users to effectively utilize these functions in their applications.