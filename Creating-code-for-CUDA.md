This description is about building the file .cu with CUDA code.
This code was prepared with Python Script.

`FileBuilder.py` is a class that takes as arguments:
output file name
constructions created by parser

screen1.png

Run the code below:

`>>> python main.py`

To create a .cu file, functions have been created that build elementary part code such as : 

[Code building functions](https://github.com/PrzemyslawSamsel/TRACOParser/wiki/Code-building-functions)
``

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



