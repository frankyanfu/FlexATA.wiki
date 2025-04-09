# Getting Started with FlexATA

Welcome to the FlexATA package! This guide will help you set up and start using FlexATA for your form assembly needs. 

## Prerequisites

Before you begin, ensure you have the following installed on your system:

- Python 3.6 or higher
- pip (Python package installer)

## Installation

To install the FlexATA package, follow these steps:

1. Open your terminal or command prompt.
2. Run the following command to install FlexATA via pip:

   ```bash
   pip install FlexATA
   ```

3. Verify the installation by importing FlexATA in a Python shell:

   ```python
   import FlexATA
   ```

If you do not encounter any errors, the installation was successful!

## Basic Usage

Once you have installed FlexATA, you can start using it to create forms. Here’s a simple example to get you started:

```python
import pandas as pd
from FlexATA.form_builder import FormBuilder
from FlexATA.utility import read_in_data

# Load your item pool data
item_pool = read_in_data(data_name="pool")

# Initialize the FormBuilder
form_builder = FormBuilder()
form_builder.pool = item_pool
form_builder.number_of_forms = 3
form_builder.number_of_items_per_form = 10

# Create item variables
form_builder.create_item_by_form_variables()

# Solve the problem
form_builder.solve_problem(timeLimit=60, msg=True)

# Check the results
print("Optimal solution found: ", form_builder.status)
```

## Next Steps

Now that you have FlexATA installed and running, you can explore more advanced features such as:

- Content constraints
- Item usage constraints
- Information constraints

For detailed examples and documentation, check out the [Examples](Examples) section of the wiki.

If you have any questions or need further assistance, refer to the [FAQ](FAQ.md) or [Contributing](Contributing.md) sections for more information. Happy form building!