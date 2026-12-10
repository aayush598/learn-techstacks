# 3. State Representation

## Options
- tuple key `(i,mask,prev)`
- integer encoding: `i*(m+1)+j`
- bitmask integer
- dict for sparse

## Examples
- grid: `(r,c)`
- string: `(i,j)`
- stock: `(i,hold,k)`
- TSP: `(mask,i)`

## Edge cases
- tuple creation overhead
- use local variables in loops
- avoid string keys in tight loops
