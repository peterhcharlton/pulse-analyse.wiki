# Using PulseAnalyse

This page provides an overview of how to use PulseAnalyse.

## Pre-requisites

You will need three items to run PulseAnalyse:

1. A [Matlab](http://www.mathworks.com) &reg; installation
2. The PulseAnalyse [code](https://github.com/peterhcharlton/pulse-analyse/archive/master.zip)
3. Some data to analyse (such as the [example data](https://github.com/peterhcharlton/pulse-analyse/wiki/Examples))

## Basic Functionality

PulseAnalyse can be used to analyse either a single pulse wave, or a pulsatile signal containing multiple pulse waves. The input data, *S*, should be prepared as a structure with the following fields:

* S.v : a vector of signal amplitudes
* S.fs : the sampling frequency (in Hz)
* S.ht : (optional) the subject's height (in metres)

At its simplest, PulseAnalyse can be called using

``[pw_inds,fid_pts] = PulseAnalyse(S);``

This will calculate the pulse wave indices (*pw_inds*) and provide the amplitudes and timings of the fiducial points (*fid_pts*) on the pulse wave (or pulsatile signal) provided by *S*. You can quickly get started with an example pulse wave by following the *[Analysing a single pulse wave example](Examples#analysing-a-single-pulse-wave)*.