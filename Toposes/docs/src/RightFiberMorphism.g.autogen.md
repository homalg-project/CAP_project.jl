
```jldoctest RightFiberMorphism.g
julia> using CAP, CartesianCategories, FinSetsForCAP, Toposes

julia> true
true

julia> a = FinSet( 3 )
|3|

julia> b = FinSet( 2 )
|2|

julia> right = RightFiberMorphism( a, b )
|128| → |8|

```
