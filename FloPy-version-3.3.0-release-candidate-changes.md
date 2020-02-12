### Version 3.3.0: _target release date 12/15/2019_

* Dropped support for python 2.7
* Switched from [pangeo binder](https://aws-uswest2-binder.pangeo.io/) binder to [mybinder.org binder](https://mybinder.org)
* Added support for MODFLOW 6 Skeletal Compaction and Subsidence (CSUB) package
* Bug fixes:

    * Fix issue in MNW2 when the input file had spaced between lines in Dataset 2. [#736](https://github.com/modflowpy/flopy/pull/736)
    * Fix issue in MNW2 when the input file uses wellids with inconsistent cases in Dataset 2 and 4. Internally the MNW2 will convert all wellids to lower case strings. [#736](https://github.com/modflowpy/flopy/pull/736)
    * Fix issue with VertexGrid plotting errors, squeeze proper dimension for head output, in `PlotMapView` and `PlotCrossSection` 
    * Fix issue in `PlotUtilities._plot_array_helper` mask MODFLOW-6 no flow and dry cells before plotting
    * Removed assumption that transient SSM data appears in the first stress period [#754](https://github.com/modflowpy/flopy/issues/754) [#756](https://github.com/modflowpy/flopy/issues/754).  Fix includes a new autotest ([t068_test_ssm.py](https://github.com/modflowpy/flopy/blob/develop/autotest/t068_test_ssm.py)) that adds transient concentration data after the first stress period.
    * Fix issues with add_record method for MfList [#758](https://github.com/modflowpy/flopy/pull/758)

#### New notebooks
* [flopy3.3_PlotMapView](https://github.com/modflowpy/flopy/blob/develop/examples/Notebooks/flopy3.3_PlotMapView.ipynb)
* [flopy3.3_PlotCrossSection](https://github.com/modflowpy/flopy/blob/develop/examples/Notebooks/flopy3.3_PlotCrossSection.ipynb)

#### Removed notebooks
* flopy3_MapExample.ipynb
* flopy3_PlotCrossSection_demo.ipynb
* flopy3_PlotMapView_demo.ipynb
* flopy3_UnstructuredGridPlotting.ipynb
* flopy3_mf6_BasicPlotting.ipynb
* flopy3_mf6_plotting_freyberg.ipynb

#### Modified notebooks
* minor tweak to flopy3_MT3DMS_examples.ipynb, problem 10: set top (north) and bottom (southern) boundary condition equal to constant head to match original problem input distributed with MT3DMS v5.3



