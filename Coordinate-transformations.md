To transform a coordinate from one CoordinateReferenceSystem to another you must used the CoordinateTransformationFactory. 

Below the method : 

Give crs1, crs2 be two different CoordinateReferenceSystems.

Set a coordinate as a double[] array representing a geoposition in crs1.

Get the CoordinateOperation methods to transform the input coordinate from crs1 to crs2.


**Pseudo-code**
```
List<CoordinateOperation> coordOps = CoordinateTransformationFactory.createCoordinateOperations(crs1,crs2);

// Note that we get a List and not a single CoordinateTransformation, because several methods may exist to
// transform a position from crs1 to crs2

if (coordOps.size() != 0) {
    // Test each transformation method (generally, only one method is available)
    for (CoordinateOperation op : coordOps) {
        // Transform coord using the op CoordinateOperation from crs1 to crs2
        double dd  = op.transform(coord);
    }
}
```

**Note :** The createCoordinateOperations cannot take VerticalCRS in its arguments. To perform a transformation between two VerticalCRS, you must use CompoundCRS ans three-dimensional coordinate. In most cases, transformation between VerticalCRS uses grids that need planimetric coordinates and thus required CompoundCRS anyway.