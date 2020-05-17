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