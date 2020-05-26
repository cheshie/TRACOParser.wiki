## Examples
-----------
Continuing with a new set of examples, there are 4 more examples to show usage of this Parser library.

### Example 1 - example_matrix
The first example shows parsing of matrix multiplication:

Input file looks as follows: 
![Example 1](https://github.com/PrzemyslawSamsel/TRACOParser/blob/master/img/Example_more_matrix_multiplication.png)

In order to parse this example, run the following code: 
 ```python
>>> from Parser.Parser import Parser
>>> ps = Parser(r'Examples\example_matrix\example_matrix.c',
...             r'Examples\example_matrix\values.json')
>>>
>>> _ = ps.readfile()
```


Firstly, we declare Parser object, by pointing to the example file and its variables declaration that is contained in values.json file. It is important to use Python raw string (r"...") because it allows to escape special characters, such as "\". Then, the parsing procedure starts (*readfile()*). The results are as follows:

![Example 1 - OUT](https://github.com/PrzemyslawSamsel/TRACOParser/blob/master/img/Example_more_OUT_matrix_multiplication.png)

### Example 2 - loop2
The following example implements embedded pragma instruction - here the second for is marked as parallel

Input file looks as follows: 

![Example 1](https://github.com/PrzemyslawSamsel/TRACOParser/blob/master/img/Example_more_loop2.png)

In order to parse this example, run the following code: 
 ```python
>>> from Parser.Parser import Parser
>>> ps = Parser(r'Examples\loop2\loop2.c',
...             r'Examples\loop2\values.json')
>>>
>>> _ = ps.readfile()
```


Similarly, we passed path to the generated file and file with declaration of its variables. As highlighted below, second FOR is marked as parallel (because of **pragma** instruction above): 

![Example 2](https://github.com/PrzemyslawSamsel/TRACOParser/blob/master/img/Example_more_OUT_loop2.png)


### Example 3 - doitgen
Just another example, this time with many embedded for instructions.

Input file looks as follows: 

![Example 3](https://github.com/PrzemyslawSamsel/TRACOParser/blob/master/img/Example_more_doitgen.png)

In order to parse this example, run the following code: 
 ```python
>>> from Parser.Parser import Parser
>>> ps = Parser(r'Examples\doitgen\doitgen.c',
...             r'Examples\doitgen\values.json')
>>>
>>> _ = ps.readfile()
```

As shown on the image below, Parser generated list with one for, inside this for is another for, and inside there are two embedded fors etc. 

![Example 3](https://github.com/PrzemyslawSamsel/TRACOParser/blob/master/img/Example_more_OUT_doitgen.png)