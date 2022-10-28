## Guide for indexing used in EinsteinPy Symbolic
Let us use the Riemann Tensor, $R_{abcd}$, here, since it is commonly calculated and is one of the more complex tensors supported by EinsteinPy. Also, let us represent indices by colors. We will use the following convention: $\color{#D13649}a\color{#EA8702}b\color{#E8D215}c\color{#41BAC0}d$.

![image](https://user-images.githubusercontent.com/31299799/198575533-24f6b6d4-1e95-4885-8fa7-3424aad76ff2.png)

$\textemdash$ designates the elements. So, to summarize:
* The first index, $\color{#D13649} a$, denotes the first axis or rows of the overall matrix representation.
* The second index, $\color{#EA8702} b$, denotes the second axis or columns of the overall matrix representation.
* The third index, $\color{#E8D215} c$, denotes the third axis or rows of each of interior matrices.
* The fourth index, $\color{#41BAC0} d$, denotes the fourth axis or columns of each of interior matrices.

A simple way to know the index of a component is to start from the interior matrices and then get $\color{#41BAC0} d, \color{#E8D215} c, \color{#EA8702} b, \color{#D13649} a$ in order. For example, for $f(x)$ in the above matrix, we find $d = 2$, $c = 0$, $b = 1$, a = 3. So, this is equivalent to $R[3, 1, 0, 2] = f(x)$. Note that this does not say anything about whether the indices are lower (covariant) or upper (contravariant) and neither do the operations of lowering or raising indices affect this indexing system. The individual components of $R$ and hence the matrix representation can of course change after those operations. 
