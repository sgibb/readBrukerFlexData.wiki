The acqu and acqus file (they are identical) store information about the experiment. Also you find the coefficents to calculate the [TOF](http://en.wikipedia.org/wiki/Time-of-flight) and the corresponding mass values.

The acqu file contains *key-value-pairs* divided by an `=`. Each *key* starts with two `#`:

    ##TITLE=  XMASS Parameter file
    ##JCAMPDX=  5.0
    ##DATATYPE=  CONTINUOUS MASS SPECTRUM
    ##ORIGIN=  XMASS, Bruker-Daltonics (USA) and Bruker-Daltonik (GER)
    ##OWNER=  TOF User
    ##SPECTROMETER/DATASYSTEM=  Bruker Flex Series
    ##.SPECTROMETER TYPE=  TOF
    ##.INLET=  DIRECT
    ##.IONIZATION MODE=  LD+
    ##$ACQMID= 0 
    ##$ACQVSMA= 3 
    ##$ACQVSMI= 0 
    ##$ADC= 1 

## TOF calculation

* `##$TD`: total number of measured time periods
* `##$DELAY`: first measured intensity after `##$DELAY` ns (t_0)
* `##$DW`: ns between each measurement point

To calculate the different time points: `##$DELAY + 0:(##$TD - 1) * ##$DW`

```s
tof <- as.double(metaData$timeDelay + ((0:(metaData$number-1)) * metaData$timeDelta))
```

## mass calculation

* `##$ML1` mass calibration constant 1
* `##$ML2` mass calibration constant 2
* `##$ML3` mass calibration constant 3

Here we use the equation described in [Titulaer et al 2006](http://www.ncbi.nlm.nih.gov/pubmed/16953879); see implementation: https://github.com/sgibb/readBrukerFlexData/blob/master/R/tof2mass-functions.R

## HPC mass calculation
Bruker Daltonics doesn't explain how their **H**igh **P**recision **C**alibration works. All formula are results of *trial and error* and partly based on [Gobom et al 2002](http://www.ncbi.nlm.nih.gov/pubmed/12175185). HPC is a high order polynomial calibration (`c0 + c1*mass + c2*mass^2 + ... + cn*mass^n`). In the *acqu* file you find the following string, e.g.:

    ##$HPCStr= < V1.0CHPCData  Order 10 vCoeff V1.0VectorDouble 11 -0.30899977070432588 0.00012359234583847467 1.493619815861809e-006 -2.7525708852997263e-009 2.2224914282887503e-012 -9.267322574910882e-016 1.4960981457711781e-019 3.0715708656370546e-023 -1.8530337885161092e-026 3.203442186133685e-030 -1.9959759254400677e-034  c2 -0.048940611526270571 c0 225.86975630715625 minMass 736.50266799999997 maxMass 3814.7214599999998 bUse 1 endCHPCData >

The support for HPC isn't fully compatible yet. It seems that the calibration is only defined between `minMass` and `maxMass`. Please see the implementation for details: https://github.com/sgibb/readBrukerFlexData/blob/master/R/hpc-functions.R

The meaning of `c0` (`##$Hpcgc0`) and `c2` (`##$Hpcgc2`) is unknown.

## general information

* `##$BYTORDA` the [endianness](http://en.wikipedia.org/wiki/Endianess) of [[fid|fid-file]] file (`0`: little, `1`: big)

See also: https://github.com/sgibb/readBrukerFlexData/blob/master/R/readAcquFile-functions.R