Matrices resulting from Kronecker products yield block matrices.  In some situations, you want to be able to index into the blocks.  An obvious solution is to compute slice indices.  For instance, if we have an $m\times p$ and $n \times q$ matrices, with a Kronecker product of $nm \times pq$, we could access the $i,j$-th block as so:

    mat[range(i*n,(i+1)*n), range(j*q, (j+1)*q)]

However, if you are frequently accessing blocks, all these index calculations can get tiresome. A useful trick is to rearrange the matrix into a tensor form, such that the blocks can be recovered directly using $i,j$ indexing.  For this same matrix, one would proceed

    mat = mat.reshape(m,n,p,q)
    mat[i,:,j,:] # i,j-th block

The best part is that `numpy.reshape` merely returns a view and not a new copy.