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
            init={
                'name': 'i', 
                'value': 0
            }, 
            end_condition={
                'var': 'i', 
                'value': 'N- 1'
            }, 
            increment={
                 'var': 'i', 
                 'inc': 1
            }, 
            instructions=[
                <Parser.Constructions.Constructions object at 0x105c54550> -> for_n(
                    init={
                        'name': 'j', 
                        'value': 0
                    }, 
                    end_condition={
                        'var': 'j', 
                        'value': 'N- 1'
                    }, 
                    increment={
                        'var': 'j', 
                        'inc': 1
                    }, 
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

<h2>Generated CUDA file</h2>

File which was created with FileBuilder class was presented below:

``` cuda
#include <iostream>
#define N 5

using namespace std;

typedef int arrtype[N];

__global__ void MyKernel(int d_A[N][N]) {
    int row = blockIdx.y * blockDim.y + threadIdx.y; 
    int col = blockIdx.x * blockDim.x + threadIdx.x; 

    int h = N;
    int w = N;
    int j;

    if(row >= h || col >= w)
        return;

    for(j = 0; j < N; j = j + 1) {
	d_A[threadIdx.x][j] = 8;
    }
}

int main() { 
    int rows = N;
    int cols = N;
    arrtype *dA;
    int** A =  new int*[rows];
    A[0] = new int[rows*cols];

    for(int i = 1; i < rows; ++i) {
        A[i] = A[i-1] + cols;
    }

    for(int i = 0; i < 4; ++i) {
        for(int j = 0; j < 4; ++j) {
            A[i][j]=8;
        }
    }

    cudaMalloc((void **)&dA, sizeof(int) * rows * cols);
    cudaMemcpy(dA, A[0], sizeof(int) * rows * cols, cudaMemcpyHostToDevice);

    MyKernel<<<N, N>>>(dA);

    cudaMemcpy(A[0], dA, sizeof(int) * rows * cols, cudaMemcpyDeviceToHost);

    delete A[0];
    delete A;

    cudaFree(dA);
}

```