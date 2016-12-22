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

Test Errors:
I kept hitting an errors when trying to install `libaec`. Finally I found some changes on the project website:
https://gitlab.dkrz.de/k202009/libaec/commit/9bd2d0857cdc6375ad7570516f064eb264530378

So I grabbed the 1.0 version of the source:
https://gitlab.dkrz.de/k202009/libaec/uploads/631e85bcf877c2dcaca9b2e6d6526339/libaec-1.0.0.tar.gz

And replaced the `tests/sampledata.sh` file in `wgrib2/libaec-0.3.3.tar.gz` with the one in the above file. What a pain!
