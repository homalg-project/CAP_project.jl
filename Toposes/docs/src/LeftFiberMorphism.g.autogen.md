
```jldoctest LeftFiberMorphism.g
julia> using CAP, CartesianCategories, FinSetsForCAP, Toposes

julia> true
true

julia> a = FinSet( 2 )
|2|

julia> b = FinSet( 3 )
|3|

julia> left = LeftFiberMorphism( a, b )
|128| → |8|

```
