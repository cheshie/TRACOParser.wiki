## matrix-multipication

``` c
for(i = 0; i < r1; i++)
    for(j = 0; j < c2; j++)
        for(k = 0; k < c1; k++)
        {
            mult[i][j] += a[i][k] * b[k][j];
        }
```

The structure of the object obtained after parsing example no. 2 has the following form:

```
File_struct(
    variables={
        'r1': {
            'value': 5, 
            'dtype': 'int', 
            'permissions': ''
        }, 
        'r2': {
            'value': 5, 
            'dtype': 'int', 
            'permissions': ''
        }, 
        'c2': {
            'value': 5, 
            'dtype': 'int', 
            'permissions': ''
        }, 
        'c1': {
            'value': 5, 
            'dtype': 'int', 
            'permissions': ''
        }, 
        'mult': {
            'name': 'mult', 
            'dtype': 'int', 
            'size': ('c1', 'r2'), 
            'permissions': 'R'
        }, 
        'a': {
            'name': 'a', 
            'dtype': 'int', 
            'size': ('r1', 'c1'), 
            'permissions': 'W'
        }, 
        'b': {
            'name': 'b', 
            'dtype': 'int', 
            'size': ('r2', 'c2'), 
            'permissions': 'W'
        }
    }, 
    instructions=[
        <Parser.Constructions.Constructions object at 0x10448bc90> -> for_n(
            init={
                'name': 'i', 
                'value': 0
            }, 
            end_condition={
                'var': 'i', 
                'value': 'r1- 1'
            }, 
            increment={
                'var': 'i', 
                'inc': 1
            }, 
            instructions=[
                <Parser.Constructions.Constructions object at 0x10448bd90> -> for_n(
                    init={
                        'name': 'j', 
                        'value': 0
                    }, 
                    end_condition={
                        'var': 'j', 
                        'value': 'c2- 1'
                    }, 
                    increment={
                        'var': 'j', 
                        'inc': 1
                    }, 
                    instructions=[
                        <Parser.Constructions.Constructions object at 0x10448bd50> -> for_n(
                            init={
                                'name': 'k', 
                                'value': 0
                            }, 
                            end_condition={
                                'var': 'k', 
                                'value': 'c1- 1'
                            }, 
                            increment={
                                'var': 'k', 
                                'inc': 1
                            }, 
                            instructions=[
                                {
                                    'var': 'mult', 
                                    'index': '[i][j]', 
                                    'val': 'mult[i][j] + a[i][k] * b[k][j]', 
                                    'original_line': 'mult[i][j] += a[i][k] * b[k][j];'
                                }
                            ], 
                            variables={}, 
                            is_parallel=False, 
                            original_line='for(k = 0; k < c1; k++)'
                        )
                    ], 
                    variables={}, 
                    is_parallel=False, 
                    original_line='for(j = 0; j < c2; j++)'
                )
            ], 
            variables={}, 
            is_parallel=False, 
            original_line='for(i = 0; i < r1; i++)'
        )
    ]
)
```
Each of next nesting level instructions is new Construction class object. Building method implement the constant things inside the CUDA file. Inside logic builder function, all levels of nesting objects have checked. Next appropriate parameters were forwarded to file building methods.

Generated CUDA file
File which was created with FileBuilder class was presented below:

``` cuda
#include <iostream>

#define r1 5
#define r2 5
#define c2 5
#define c1 5

using namespace std;

typedef int arrtype[r1];
typedef int arrtype[r2];
typedef int arrtype[c2];
typedef int arrtype[c1];


 __global__ void MyKernel(int d_a[r1][c1],int d_b[r2][c2],int d_mult[r1][c2]) {
    int row = blockIdx.y * blockDim.y + threadIdx.y;
    int col = blockIdx.x * blockDim.x + threadIdx.x;

    int h = r1;
    int w = c1;
    if(row >= h || col >= w)
        return;

    for(int j = 0; j < c2- 1; j = j + 1) {
        for(int k = 0; k < c1- 1; k = k + 1) {
            d_mult[threadIdx.x][j]= d_mult[threadIdx.x][j] + d_a[threadIdx.x][k] * d_b[k][j];
        } 
    }
}

int main() {
    arrtype *dA;
    arrtype *dB;
    arrtype *dMult;
    
    int** a =  new int*[r1];
    a[0]= new int[r1*c1];
    
    for(int i = 1; i < r1; i = i + 1) {
        a[I] = a[i-1] + c1;
    }

    int** b =  new int*[r2];
    b[0] = new int[r2*c2];
    
    for(int i = 1; i < r2; i = i + 1) {
        b[I] = b[i-1] + c1;
    }

    int** mult =  new int*[r1];
    mult[0]= new int[r1*c2];

    for(int i = 1; i < r1; i = i + 1) {
        mult[I] = mult[i-1] + c1;
    }

    cudaMalloc((void **)&dA, sizeof(int) * r1* c1);
    cudaMalloc((void **)&dB, sizeof(int) * r1* c1);
    cudaMalloc((void **)&dMult, sizeof(int) * r1* c2);

    cudaMemcpy(dA, a[0], sizeof(int) * r1 * c1, cudaMemcpyHostToDevice);
    cudaMemcpy(dB, b[0], sizeof(int) * r2 * c1, cudaMemcpyHostToDevice);
    cudaMemcpy(dMult, mult[0], sizeof(int) * r1 * r2, cudaMemcpyHostToDevice);

    MyKernel<<<c2,c1>>>(dA,dB,dMult);

    cudaMemcpy(mult[0], dMult, sizeof(int) * r1 * r2, cudaMemcpyDeviceToHost);

    delete a[0];
    delete a;
    cudaFree(dA);

    delete b[0];
    delete b;
    cudaFree(dB);

    delete mult[0];
    delete mult;
    cudaFree(dMult);
}
```