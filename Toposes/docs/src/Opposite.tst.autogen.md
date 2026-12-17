

julia> true
true

julia> Length( ListInstalledOperationsOfCategory( SkeletalFinSets ) )
385

julia> BooleanAlgebras = Opposite( SkeletalFinSets )
Opposite( SkeletalFinSets )

julia> Length( ListPrimitivelyInstalledOperationsOfCategory( BooleanAlgebras ) )
290

julia> Length( ListInstalledOperationsOfCategory( BooleanAlgebras ) )
310

julia> Opposite( BooleanAlgebras )
SkeletalFinSets

julia> FS = Opposite( WrapperCategory( BooleanAlgebras, @rec( ) ) )
Opposite( WrapperCategory( Opposite( SkeletalFinSets ) ) )

julia> Length( ListPrimitivelyInstalledOperationsOfCategory( FS ) )
290

julia> Length( ListInstalledOperationsOfCategory( FS ) )
322
