Needed wget:
`$ brew install wget`

Needed gfortran: (this took forever!)
`$ brew install gcc`

Needed XCode command-line tools:
`https://developer.apple.com/download/more/?=for%20Xcode`

Download:
```
$ wget ftp://ftp.cpc.ncep.noaa.gov/wd51we/wgrib2/wgrib2.tgz
$ tar -xvf wgrib2.tgz
$ cd grib2
```

Make: (I had to use sudo, it told me that the compiler couldn't create executables)
```
$ sudo make
```

