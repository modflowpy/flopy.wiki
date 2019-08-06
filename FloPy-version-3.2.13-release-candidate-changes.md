### Version 3.2.13

* ModflowFlwob: Variable `irefsp` is now a zero-based integer ([#596](https://github.com/modflowpy/flopy/pull/596))
* ModflowFlwob: Added a load method and increased precision of `toffset` when writing to file ([#598](https://github.com/modflowpy/flopy/pull/598)) **Joe Hughes says: ["_**I will have to remember to update the supported packages markdown prior to the release (maybe you can add a note in the wiki).**_"](https://github.com/modflowpy/flopy/pull/598#issuecomment-505162094)
* New feature GridIntersect ([#610](https://github.com/modflowpy/flopy/pull/610)): The GridIntersect object allows the user to intersect shapes (Points, LineStrings and Polygons) with a MODFLOW grid. These intersections return a numpy.recarray containing the intersection information, i.e. cell IDs, lengths or areas, and a shapely representation of the intersection results. Grids can be structured or vertex grids. Two intersections methods are implemented: `"structured"` and `"strtree"`: the former accelerates intersections with structured grids. The latter is more flexible and also works for vertex grids. The GridIntersect class is available through `flopy.utils.gridintersect`. The functionality requires the Shapely module. See the [example notebook](https://github.com/modflowpy/flopy/blob/develop/examples/Notebooks/flopy3_grid_intersection_demo.ipynb) for an overview of this new feature.
* Modify NAM and MFList output files to remove excessive whitespace ([#622](https://github.com/modflowpy/flopy/pull/622))
* Deprecate `crs` class from `flopy.utils.reference` in favor of `CRS` class from `flopy.export.shapefile_utils` ([#608](https://github.com/modflowpy/flopy/pull/608))

* Bug fixes:

    * When using the default `iuzfbnd=None` in the `__init__` routine of mtuzt.py, instantiation of IUZBND was generating a 3D array instead of a 2D array.  Now generates a 2D array
    * ModflowSfr2 `__init__` was being slowed considerably by the `ModflowSfr2.all_segments` property method. Modified the `ModflowSfr2.graph` property method that describes routing connections between segments to handle cases where segments aren't listed in stress period 0.
    * When loading a MF model with UZF active, item 8 ("`[IUZROW]` `[IUZCOL]` `IFTUNIT` `[IUZOPT]`") wasn't processed correctly when a user comment appeared at the end of the line
    * MODFLOW-6 DISU JA arrays are now treated as zero-based cell IDs. JA, IHC, CL12 are outputted as jagged arrays.
    * Models with multiple MODFLOW-6 WEL packages now load and save correctly.
    * Exporting individual array and list data to a shapefile was producing an invalid attribute error. Attribute reference has been fixed.
    * Fix UnboundLocalError and typo with `flopy.export.shapefile_utils.CRS` class ([#608](https://github.com/modflowpy/flopy/pull/608))
    * Fix Python 2.7 issue with `flopy.export.utils.export_contourf` ([#625](https://github.com/modflowpy/flopy/pull/625))