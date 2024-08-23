# Naming
## Variables
* Export and all other vars will be snake_case ie. `@export var_name`
* Constants will be capital snake_case ie. `const CONST_VAR`
## Function Naming
We will use PascalCase for functions, ordinarily functions should start with a capital letter and have a capital letter for each new word. 
`func FuncName()`
#### Operands
By convention we will have `self` be the first operand, and if not then any sort of function that takes in the character object followed by, input, and when necessary delta.

Use the same naming convention as variables and use type annotations for non self operands ie. `func DoSomething(self, delta: float)`
## Class Naming
Use PascalCase the same as function naming ie. `class_name ClassName`.
# Gdformat
Please run `gdformat --line-length 100 *` in the scripts folder before pushing.


