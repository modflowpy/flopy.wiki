### Version 3.3.1: _target release date 06/12/2020_

#### Changes

* Add support for support for simple, moderate, complex solver setting for MODFLOW-USG (https://github.com/modflowpy/flopy/pull/906)
* Add support for STR package IRDFLG and IPTFLG flags (https://github.com/modflowpy/flopy/pull/905)
* Add support to Mf6ListBudget for reading budget information for multiple packages of the same type (https://github.com/modflowpy/flopy/pull/900)
* Improve GridIntersect (#903), derive intersection method from grid type, improve performance of intersection operations in vertex mode, add intersects() method for fast check which cells intersect with shape, add option to skip building STR-tree in vertex mode.
* Bug fixes:

    * Fix issue with ZoneBudget class for case where active cells are located in zone 0 [#882](https://github.com/modflowpy/flopy/issues/882)
    * Fix issue with GridIntersect (#845) for intersecting with vertex grids (locally refined grids).
    * Fix n

#### New notebooks
* [tag1](https://github.com/modflowpy/flopy/blob/develop/examples/Notebooks/Notebook1.ipynb)
* [tag2](https://github.com/modflowpy/flopy/blob/develop/examples/Notebooks/Notebook2ipynb)

#### Removed notebooks
* RemovedNotebook1.ipynb
* RemovedNotebook2.ipynb

#### Modified notebooks
* minor tweak to Notebook x



