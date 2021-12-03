# Coding Standards: (Python)

### Naming Conventions:

### Variable Name: 

Variable name should in lower case. For multiple word variable the should in **“lower_case_with_underscores”.**

**Example:**

          id 
          name_of_teacher 
          name_of_student  
Boolean type variable will start with “is/has/have” (It’s not mandatory. You can use general naming convention).

**Example:**

           has_submitted = True


### Constants Name:

Constants are usually defined on a module level and written in all capital letters with underscores separating words.

**Examples:**

MAX_OVERFLOW
TOTAL

### Method Name:

Method name should in lower case. For multiple word variable the should **“lower_case_with_underscores”**.

**Example:**

def say_welcome():
….print("Welcome")


### Package and Module Names:

Package or module name should in lower case and short. For multiple word variable the should in **“lower_case_with_underscores”**.

### Class Name:

Class names should normally use the Pascal Casing convention.

**Example:**

class Myclass: <br>
….spent = 500


### Exception Names:

Because exceptions should be classes, the class naming convention applies here. However, you should use the suffix _“Error”_ on your exception names (if the exception actually is an error).


### Indentation:

Use 4 spaces per indentation level.

**Example:**

if (this_is_one_thing and <br>
….that_is_another_thing): <br>
….do_something()

