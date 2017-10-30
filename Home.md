SuperNova Analysis ToolKit is a series of programs and libraries intended for use in anaylzing supernova spectra, with an emphasis on Type Ia supernova, and a further emphasis on the supernova-shell interaction models developed by Mulligan & Wheeler ([MNRAS 467 778, 2017](https://academic.oup.com/mnras/article-lookup/doi/10.1093/mnras/stw3383)). 

# Dependencies
* ([BWM801 engine](https://github.com/astronaos/BWM801)) (Optional, required for FitViz and OSCIn-SuShI)
* jsoncpp 1.7.4 or later
* libxml2 
* ([xlibs 1.1.0 or later](https://github.com/astrobit/xlibs))
* ([es 0.100.0 or later](https://github.com/astrobit/es))
* libtool
* pkg-config
* automake
* autoconf
* autoconf-archive

# Installation
* `libtoolize`
* `aclocal`
* `automake`
* `automake --add-missing`
* `automake`
* `autoconf`
* `autoreconf`
* `configure` you may want to specify an installation path using `--prefix=/your/install/path`
* `make`
* `make install`

