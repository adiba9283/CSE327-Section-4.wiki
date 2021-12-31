# unittest — Unit testing framework 

[Python Unit Testing](https://www.tutorialspoint.com/unittest_framework/unittest_framework_overview.htm)

## Overview
The unittest unit testing framework was originally inspired by JUnit and has a similar flavor as major unit testing frameworks in other languages. It supports test automation, sharing of setup and shutdown code for tests, aggregation of tests into collections, and independence of the tests from the reporting framework.

To achieve this, unittest supports the following important concepts −

### test fixture: 
This represents the preparation needed to perform one or more tests, and any associate cleanup actions. This may involve, for example, creating temporary or proxy databases, directories, or starting a server process.

### test case:
This is the smallest unit of testing. This checks for a specific response to a particular set of inputs. unittest provides a base class, TestCase, which may be used to create new test cases.

### test suite:
This is a collection of test cases, test suites, or both. This is used to aggregate tests that should be executed together. Test suites are implemented by the TestSuite class.

### test runner:
This is a component which orchestrates the execution of tests and provides the outcome to the user. The runner may use a graphical interface, a textual interface, or return a special value to indicate the results of executing the tests.


## Creating a Unit Test

The following steps are involved in writing a simple unit test −

**Step 1** − Import the unittest module in your program.

**Step 2** − Define a function to be tested. In the following example, add() function is to be subjected to test.

**Step 3** − Create a testcase by subclassing unittest.TestCase.

**Step 4** − Define a test as a method inside the class. Name of method must start with 'test'.

**Step 5** − Each test calls assert function of TestCase class. There are many types of asserts. Following example calls assertEquals() function.

**Step 6** − assertEquals() function compares result of add() function with arg2 argument and throws assertionError if comparison fails.

**Step 7** − Finally, call main() method from the unittest module.


```
import unittest
def add(x,y):
   return x + y
   
class SimpleTest(unittest.TestCase):
   def testadd1(self):
      self.assertEquals(add(4,5),9)
      
if __name__ == '__main__':
   unittest.main()
```

**Step 8** − Run the above script from the command line.

```
C:\Python27>python SimpleTest.py
.
----------------------------------------------------------------------
Ran 1 test in 0.000s
OK
```


**Step 9** − The following three could be the possible outcomes of a test −

| Sr. No.                 | Message & Description      | 
| -----------             | ---------------------------     |
| **1**             | **OK** <br> The test passes. ‘A’ is displayed on console.     |
| **2**            | **FAIL** <br> The test does not pass, and raises an AssertionError exception. ‘F’ is displayed on console.     |
| 3             | **ERROR** <br> The test raises an exception other than AssertionError. ‘E’ is displayed on console.     |


These outcomes are displayed on the console by '.', 'F' and 'E' respectively.


## Usage

* Import unittest

* Test name must start with test_

* From terminal run command: python file_name.py

## Testing these methods:

```
def add(x, y):
    return x + y


def subtract(x, y):
    return x - y


def multiply(x, y):
    return x * y


def divide(x, y):
    if y == 0:
        raise ValueError('Can not divide by zero!')
    return x / y
```

## Test Class

```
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


if __name__ == '__main__':
    unittest.main()
```