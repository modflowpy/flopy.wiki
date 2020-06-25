## _No need to fill this out - We now have a script to scrape changes from git log in the release subdirectory_

### Version 3.3.1: _target release date 06/26/2020_

#### Changes

* Add support for support for simple, moderate, complex solver setting for MODFLOW-USG (https://github.com/modflowpy/flopy/pull/906)
* Add support for STR package IRDFLG and IPTFLG flags (https://github.com/modflowpy/flopy/pull/905)
* Add support to Mf6ListBudget for reading budget information for multiple packages of the same type (https://github.com/modflowpy/flopy/pull/900)
* Add netcdf export support for ZoneBudgetOutput [#781](https://github.com/modflowpy/flopy/pull/781)
* Improve GridIntersect (#903), derive intersection method from grid type, improve performance of intersection operations in vertex mode, add intersects() method for fast check which cells intersect with shape, add option to skip building STR-tree in vertex mode.
* feat(netcdf): use modern features from pyproj>=2.2.0. Support newer CRS and Transformer classes, but also support older Proj class from previous versions of pyproj.
* feat(CellBudgetFile): updates to automatically determine precision of budget file [#823](https://github.com/modflowpy/flopy/pull/823)
* feat(ModflowAg): Added the ModflowAg package for Modflow-NWT [#922](https://github.com/modflowpy/flopy/pull/922) 
* update(ModflowUZF): Update Modflow-UZF options and arrays for Modflow-NWT release [#922](https://github.com/modflowpy/flopy/pull/922)

* Bug fixes:

    * Fix issue with ZoneBudget class for case where active cells are located in zone 0 [#882](https://github.com/modflowpy/flopy/issues/882)
    * bug(GridIntersect): fix bug when intersecting geometries with rectangular grids with local refinement [#845](https://github.com/modflowpy/flopy/issues/845).
    * bug(GridIntersect): fix bug for converting intersection with MultiPolygons to real-world coordinates in structured method.
    * bug(GridIntersect): fix bug when polygon was partly on edge of grid cell [#916](https://github.com/modflowpy/flopy/issues/916)
    * bug(GridIntersect): fix bug intersecting linestrings moving in and out of gridcells in structured mode [#916](https://github.com/modflowpy/flopy/issues/917)
    * fix(pyproj): remove pyproj.Proj's errcheck keyword option.
    * Fix n
    * Fix PlotMapView and PlotCrossection's plot_bc method to support MAW, UZF, SFR, and multiple boundary condition package [#808](https://github.com/modflowpy/flopy/pull/808) 
    * Fix bug in ModflowSfr2.export(), updated code to use Grid for exporting [#820](https://github.com/modflowpy/flopy/pull/820)
    * Fix bug in CellBudgetFile.get_ts(), which would crash with IMETH = 6 data [#823](https://github.com/modflowpy/flopy/pull/823)
    * Fix bug in ModflowDis: update to zero based get_node() and get_lrc() for input parameters and output [#847](https://github.com/modflowpy/flopy/pull/847)
    * Fix(plot_array): update plot_array method to mask using np.ma.masked_values [#851](https://github.com/modflowpy/flopy/pull/851)
    * Update(plotting): change np.equal to np.isclose for large floating points [#851](https://github.com/modflowpy/flopy/pull/851)
    * Fix(SfrFile): Update SfrFile to include dataframe column for streambed elevation when present [#866](https://github.com/modflowpy/flopy/pull/866)
    * fix(modelgrid): fix offset for xul and yul in read_usgs_model_reference_file and attribs_from_namfile_header [#889](https://github.com/modflowpy/flopy/pull/889)
    * fix(_plot_util3d_helper): fix naming convention for mf6 plotting [#897](https://github.com/modflowpy/flopy/pull/897)
    * update(export_array): use xul and yul for affine translations [#897](https://github.com/modflowpy/flopy/pull/897)
    * fix(Seawat.modelgrid): pass lenuni from dis file to modelgrid instance [#901](https://github.com/modflowpy/flopy/pull/901)

#### New notebooks
* [tag1](https://github.com/modflowpy/flopy/blob/develop/examples/Notebooks/Notebook1.ipynb)
* [tag2](https://github.com/modflowpy/flopy/blob/develop/examples/Notebooks/Notebook2.ipynb)

#### Removed notebooks
* RemovedNotebook1.ipynb
* RemovedNotebook2.ipynb

#### Modified notebooks
* minor tweak to Notebook x



