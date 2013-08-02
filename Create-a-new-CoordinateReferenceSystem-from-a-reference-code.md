CTS includes registries that contain the definition of the main Coordinate Reference Systems used in the world. CTS can retrieve these CRS simply by their reference code (for instance : "EPSG:4326" for the Geographic Coordinate System correpsonding to WGS84 datum).

This pseudo-code explains how to create a new CoordinateReferenceSystem using this method.
```
// Create a new CRSFactory, a necessary element to create a CRS without definig one by one all its components
CRSFactory cRSFactory = new CRSFactory();

// CTS will read the EPSG registry seeking the 4326 code, when it finds it,
// it will create a CoordinateReferenceSystem using the parameters found in the registry.
CoordinateReferenceSystem crs = cRSFactory.getCRS("EPSG:4326");
```

The registries used by CTS can be found [here] (https://github.com/irstv/CTS/tree/master/src/main/resources/org/cts/registry).