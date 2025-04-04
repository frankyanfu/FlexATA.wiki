# Getting Started with the Form Assembly Package

Welcome to the Form Assembly package! This guide will help you install and set up the package, as well as provide basic usage examples to get you started.

## Prerequisites

Before you begin, ensure you have the following installed on your system:

- Python 3.6 or higher
- pip (Python package installer)
- An IDE or text editor of your choice (e.g., VS Code, PyCharm)

## Installation

To install the Form Assembly package, follow these steps:

1. **Clone the repository** (if applicable):
   Open your terminal and run the following command to clone the repository:
   ```
   git clone https://github.com/yourusername/form_assembly.git
   ```

2. **Navigate to the project directory**:
   ```
   cd form_assembly
   ```

3. **Install the package**:
   You can install the package using pip. Run the following command:
   ```
   pip install .
   ```

4. **Install required dependencies**:
   If there are any additional dependencies, you can install them using:
   ```
   pip install -r requirements.txt
   ```

## Basic Usage

Once the package is installed, you can start using it in your Python scripts. Here’s a simple example to demonstrate how to use the Form Assembly package:

```python
from build_forms.form_assembly import form_assembly
import pandas as pd

# Load your data
item_data = pd.read_excel('path_to_your_item_data.xlsx')
enemy_pairs = pd.read_excel('path_to_your_enemy_pairs.xlsx')

# Create an instance of the form_assembly class
sp = form_assembly(minimize=True)

# Set up the pool and parameters
sp.pool = item_data
sp.number_of_forms = 2
sp.number_of_items_per_form = 10

# Add constraints and objectives
sp.add_information_based_on_theta_points(theta_points=[-0.6, -0.4, 0.2, 0.4], info_targets=[2.7, 4, 4, 2.7])
sp.add_enemy_constraints(enemy_pairs=enemy_pairs, itemid_column="ItemID", enemyid_column="EnemyID")

# Solve the problem
sp.solve_problem(timeLimit=60, gapRel=0.001, gapAbs=0.001, msg=True, warmStart=False, solver="CBC")

# Access results
print(f"Delta is {sp.value(sp.delta)}")
```

## Next Steps

Now that you have the Form Assembly package installed and running, you can explore more advanced features and configurations. Check out the [API Reference](API-Reference.md) for detailed documentation on the available classes and methods, or visit the [Examples](Examples.md) page for practical use cases.

If you encounter any issues, refer to the [FAQ](FAQ.md) for common questions and solutions. Happy coding!