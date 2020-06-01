## Basic examples
First example:
``` c
#pragma omp parallel for
    for(i=0; i<N; i++)
        for(j=0; j<N; j++)
            A[i][j] = 8;
```

The structure of the object obtained after parsing example no. 1 has the following form:

```
File_struct(
    variables={
        'N': {
            'value': 5, 
            'dtype': 'int', 
            'permissions': ''
        }, 
        'A': {
            'name': 'A', 
            'dtype': 'int', 
            'size': ('N', 'N'), 
            'permissions': 'R'
        }
    }, 
    instructions=[
        'pragma', 
        <Parser.Constructions.Constructions object at 0x105c54590> -> for_n(
            init={'name': 'i', 'value': 0}, 
            end_condition={'var': 'i', 'value': 'N- 1'}, 
            increment={'var': 'i', 'inc': 1}, 
            instructions=[
                <Parser.Constructions.Constructions object at 0x105c54550> -> for_n(
                    init={'name': 'j', 'value': 0}, 
                    end_condition={'var': 'j', 'value': 'N- 1'}, 
                    increment={'var': 'j', 'inc': 1}, 
                    instructions=[
                        {
                            'var': 'A', 
                            'index': '[i][j]', 
                            'val': '8', 
                            'original_line': 'A[i][j] = 8;'
                        }
                    ],
                    variables={}, 
                    is_parallel=False, 
                    original_line='for(j=0; j<N; j++)'
                )
            ], 
            variables={}, 
            is_parallel=True, 
            original_line='for(i=0; i<N; i++)'
        )
    ]
)
```

Each of next nesting level instructions is new Construction class object. 
Building method implement the constant things inside the CUDA file. 
Inside logic builder function, all levels of nesting objects have checked. 
Next appropriate parameters were forwarded to file building methods.

