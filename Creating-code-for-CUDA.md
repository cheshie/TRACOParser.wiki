This description is about building the file .cu with CUDA code.
This code was prepared with Python Script.

Main class to creating output file is called FileBuilder.

The class was created according to the structure described here:

[Files buiding](https://github.com/PrzemyslawSamsel/TRACOParser/wiki/Files-building)

To create a .cu file, functions have been created that build elementary part code such as :

[Code building functions](https://github.com/PrzemyslawSamsel/TRACOParser/wiki/Code-building-functions)

Run the code below:

`>>> python main.py`

The file FileBuilder.p is divided into three parts :

        `building_headers()`

        `building_kernel()`

        `building_main()`


each function as the name suggests is responsible for building individual parts of code.
## `building_headres()`
The function `building_headres()` is responsible for inclusion of appropriate libraries and create variables to be used in the programme. The variables are generated from the parser object that contains the object variables :

  ```if self.phrase.variables:
            for dist in self.phrase.variables:
                if 'value' in self.phrase.variables[dist]:
                    self.file.writelines("{0} {1} {2}\n".format(
                        keyWords[0], dist, self.phrase.variables[dist]['value']))
                if 'size' in self.phrase.variables[dist]:
                    self.file.write("\n{0} {1}".format(keyWords[0], dist))
                    for elem in range(len(self.phrase.variables[dist]['size'])):
                        self.file.write("[{0}]".format(self.phrase.variables[dist]['size'][elem]))
            self.file.writelines('\n')
```
## `building_kernel()`
The function `building_kernel()` is responsible for building kernel. This is the part of the program that will be created on the graphics card. The function contains variables, conditions etc.

***
##  `building_kmain()`
The function `building_main()` is responsible for body. The part of the program that is responsible for :
* creating arrays, 
* allocating a continuous memory block,
* filling the arrays,
* copying data to the graphics card,
* copying from the graphics card
* free memory

```        if variables_matrix:
            for variable in variables_matrix['matrix']:
                try:
                    if variable['mem_cpu']:
                        self.file.writelines("\t" + self.declaration_variable(
                            "arrtype", "*" + variable['name']) + ";")
                except :
                    self.file.writelines("\t" + self.declaration_variable_with_value(
                        typesVariables[2], variable['name'],
                        self.creating_one_dimensional_array('new', typesVariables[1], "r1")) + ";\n")
                    self.file.writelines("  " + self.creating_one_dimensional_array(
                        '', variable['name'], 0) + "=" + self.creating_one_dimensional_array('new', typesVariables[0],
                                                                                          'r1*c1') + ";")
                    self.file.writelines("\n\t" + self.building_for('i', self.lt_or_gt(1, 10), 1, 1, "r1",
                                                                    self.creating_one_dimensional_array(
                                                                        '', variable['name'],
                                                                        'i') + "=" + self.creating_one_dimensional_array(
                                                                        '',  variable['name'], 'i-1') + " + c1;\n\t") + "\n")
```

***


## Output :
After he does the` main.py`,  as output we get the file  extension cuda