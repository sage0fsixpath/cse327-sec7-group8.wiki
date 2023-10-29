# Unit test: Python Unit Testing Framework

The `unittest` module is a powerful unit testing framework for Python. Inspired by JUnit, it follows a similar structure to other major unit testing frameworks in different programming languages. `unittest` allows for test automation, sharing of setup and teardown code for tests, grouping tests into collections, and decoupling tests from the reporting framework.

## Key Concepts

### Test Fixture
A test fixture represents the necessary setup and cleanup actions required to perform one or more tests. This could involve creating temporary databases, directories, or starting server processes, among other tasks.

### Test Case
A test case is the fundamental unit of testing. It checks for specific responses to a predefined set of inputs. `unittest` provides a base class, `TestCase`, which serves as a foundation for creating new test cases.

### Test Suite
A test suite is a container for grouping test cases and other test suites. It is used to organize and execute related tests together.

### Test Runner
A test runner is responsible for orchestrating the execution of tests and presenting the test results to the user. Test runners can offer graphical or textual interfaces or return a specific value to indicate test outcomes.

## Basic Example

The `unittest` module provides a wide range of tools for building and running tests. Here is a concise script that demonstrates how a subset of these tools can meet most users' needs:

```python
import unittest

class TestStringMethods(unittest.TestCase):

    def test_upper(self):
        self.assertEqual('foo'.upper(), 'FOO')

    def test_isupper(self):
        self.assertTrue('FOO'.isupper())
        self.assertFalse('Foo'.isupper())

    def test_split(self):
        s = 'hello world'
        self.assertEqual(s.split(), ['hello', 'world'])
        with self.assertRaises(TypeError):
            s.split(2)

if __name__ == '__main':
    unittest.main()

```





## Usage

To use `unittest` for testing your code, follow these steps:

1. Import the `unittest` module.
2. Create test methods with names starting with "test_".
3. From the terminal, run the following command: `python file_name.py`.





## Example: Testing Mathematical Functions

In this example, we demonstrate how to test mathematical functions using `unittest`. Let's consider a simple module named `calc` containing mathematical operations:

```python
import unittest
import calc

class TestCalc(unittest.TestCase):

    def test_add(self):
        self.assertEqual(calc.add(10, 20), 30)
        self.assertEqual(calc.add(-5, 15), 10)

    def test_subtract(self):
        self.assertEqual(calc.subtract(50, 30), 20)
        self.assertEqual(calc.subtract(5, 15), -10)

    def test_multiply(self):
        self.assertEqual(calc.multiply(10, 20), 200)
        self.assertEqual(calc.multiply(3, -9), -27)

    def test_divide(self):
        self.assertEqual(calc.divide(50, 10), 5)
        self.assertEqual(calc.divide(28, 4), 7)

```

## Guide to running PHPUnit Tests

### Run a Test Method

1. Place your cursor in/on the method you want to run.
2. Open the command menu by pressing `cmd+shift+p`.
3. Select: `Better PHPUnit: run`.

### Run a Test File

1. Open the command menu by pressing `cmd+shift+p`.
2. Select: `Better PHPUnit: run-file`.

### Run the Entire Suite

1. Open the command menu by pressing `cmd+shift+p`.
2. Select: `Better PHPUnit: run suite`.

### Run the Previous Test

1. Open the command menu by pressing `cmd+shift+p`.
2. Select: `Better PHPUnit: run previous`.
![image](https://github.com/mdkhurshidjahan/cse327-sec7-group8/assets/73737980/4d0c04c7-2a4c-43b2-9937-364fac521ee2)


