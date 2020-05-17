# Code building functions

### building_for - function to create loop for:

`    def building_for(variable, condition, start, step, stop, inside=''):`  
            `logger.info("Building for")`  
            `return f"for({variable} = {start}; {variable} {condition} {stop}; {variable} = {variable} + {step}) {{ \n\t{inside} }}"`

Description of the function arguments :
* variable - loop's variable
* condition - condition's variable
* start - init value
* step - step in loop
* stop - end value
* inside - loop body

Test building_for functions :

`self.file.writelines(self.building_for(variables[6], self.lt_or_gt(values[2], values[1]), values[2], 1, 'N', '\td_A[threadIdx.x][j] = 8;\n\t'))`


Result : 

`	for(j = 0; j < N; j = j + 1) {   `  
		    `    d_A[threadIdx.x][j] = 8;`  
	 `}`

***
### declaration_variable_with_value - function to create variable with value

`    def declaration_variable_with_value(type, name, value):`  
        `logger.info("Building var with val")`  
        `return f"{type} {name} = {value}"`

Description of the function arguments :
* type - variable type
* name - variable name
* value - init value

Test declaration_variable_with_value functions : 

`self.file.writelines("\t" + self.declaration_variable_with_value(variable['type'], variable['name'], variable['value']) + ";")`

Result : 

`int h = N;`

***
### declaration_variable - function to create variable

`    def declaration_variable(type, name):`  
        `logger.info("Building var without val")`  
        `return f"{type} {name}"`

Description of the function arguments :
* type - variable type
* name - variable name

Test declaration_variable functions : 

`self.file.writelines("\t" + self.declaration_variable(
                        variable['type'], variable['name']) + ";")`

Result : 

`int x;`

***
### creating_function - function to create function

`    def creating_function(returnType, name, typedef='', param=''):`  
        `logger.info("Building func")`  
        `return f"{typedef} {returnType} {name}({param}) {{ "`

Description of the function arguments :
* returnType - return variable type
* function name
* typedef - definition typedef
* param - parameters taken by the function

Test building_for functions :

`self.file.writelines( self.creating_function(typesVariables[0], functions[1], '', '') + "\n")`

Result :

``void main() {{``

***

### creating_two_dimensional_array - function to create two dimensional array

`    def creating_two_dimensional_array(type, name, first_dim, second_dim):`  
        `logger.info("Building array two dim")`  
        `return f"{type} {name}[{first_dim}][{second_dim}]"`


Description of the function arguments :
* type - array type
* name - array name
* first_dim - first dimension of the array
* second_dim - second dimension of the array

Description of the function arguments :
* returnType - return variable type
* function name
* typedef - definition typedef
* param - parameters taken by the function

Test building_for functions :

`self.creating_two_dimensional_array('', instr3['var'], 'i', 'j') + "=" + instr3['val'] + ";\n\t"`

Result :

`int A[i][j] = 8;`

***
### creating_one_dimensional_array - function to create array

`    def creating_one_dimensional_array(type, name, first_dim, typedef=''):`  
        `logger.info("Building array one dim")`  
        `return f"{typedef} {type} {name}[{first_dim}]"`

Description of the function arguments :
* type - array type
* name - array name
* first_dim - first dimension of the array
* typedef - definition typedef

Test building_for functions :

`self.creating_one_dimensional_array('', instr3['var'], 'i') + "=" + instr3['val'] + ";\n\t"`

Result :

`int A[0] = 8;`

***
### lt_or_gt - function for determining the sign "less than" or "greater than"

`    def lt_or_gt(startValue, endValue):`  
        `if startValue < endValue:`  
            `return '<'`  
        `else:`  
            `return '>'`

Description of the function arguments :
* type - variable type
* name - variable name

Test building_for functions :

`self.lt_or_gt(1, 10)`

Result :

`<`