# Installation Instructions for FlexATA

## Prerequisites

Before installing the FlexATA package, ensure that you have the following prerequisites:

- Python 3.10 or higher
- pip (Python package installer)

## Installation Steps

1. **Clone the Repository**:
   Open your terminal and clone the FlexATA repository using the following command:

   ```bash
   git clone https://github.com/yourusername/FlexATA.git
   ```

2. **Navigate to the Directory**:
   Change your working directory to the cloned repository:

   ```bash
   cd FlexATA
   ```

3. **Install Required Packages**:
   Use pip to install the required packages. You can do this by running:

   ```bash
   pip install -r requirements.txt
   ```

4. **Install FlexATA**:
   Finally, install the FlexATA package using pip:

   ```bash
   pip install .
   ```

## Verification

To verify that the installation was successful, you can run the following command in your Python environment:

```python
import FlexATA
print(FlexATA.__version__)
```

If you see the version number printed without any errors, the installation was successful.

## Additional Configuration

If you need to configure any additional settings or dependencies, please refer to the documentation in the `Getting-Started.md` file.

## Troubleshooting

If you encounter any issues during installation, please check the FAQ section for common problems and solutions. If your issue persists, consider opening an issue on the GitHub repository for further assistance.
