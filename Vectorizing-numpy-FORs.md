Assuming you have a matrix of dim

Create position matrices:
> x, y = np.meshgrid(range(dim[0]), range(dim[1]), indexing='ij')

**NOTE:** Now you don't have to mantain the matrix structure (you can if it doesn't affect but may make things easier)

Convert matrix to vector:
> z = z.flatten()

Understanding axis:
`Sobre quina dimensio fas la operació:  a[i] - sobre la primera,  a[i][j] -segona, ...`

Stack matrices:
> v = np.stack((x, y, z), axis=0)

Swap axes:
> np.swapaxes(v[:-1], 0, 1)

Apply weird function element-wise
> def f(a):

>        return a

>   v = np.apply_along_axis(f, 0, v)

Masks:
> mask = (array > threshold).astype(float)