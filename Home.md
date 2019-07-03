# PulseAnalyse

This page provides an overview of PulseAnalyse, a tool for analysing arterial pulse waves. Detailed technical information is available from the pages listed on the right hand side. 

> ***News:** This set of wiki pages is currently being prepared for the release of the first version of PulseAnalyse. We hope to release the code shortly. We apologise for any inconvenience.*

1. <a href="#what_is">What is PulseAnalyse?</a>

2. <a href="#why">Why is PulseAnalyse helpful?

3. <a href="#how_design">How is PulseAnalyse designed?

4. <a href="#where_download">Where can I download PulseAnalyse?

5. <a href="#how_more">How can I find out more?

6. <a href="#what_not">What does PulseAnalyse not do?

<a name="what_is" />

## What is PulseAnalyse?

PulseAnalyse is a tool for extracting features and measurements from arterial pulse waves. It has been designed for use with arterial pulse wave signals, such as arterial blood pressure and photoplethysmogram signals. First reported in [this article (in preparation)](https://peterhcharlton.github.io/pwdb/pwdb_article.html), it is available in Matlab &reg; code. The [PulseAnalyse project website](https://peterhcharlton.github.io/pulse-analyse/index.html) contains additional material such as [publications](http://peterhcharlton.github.io/pwdb/publications.html) arising from the project.

<a name="why" />

## Why is PulseAnalyse helpful?

PulseAnalyse is a helpful resource for researchers in the field of pulse wave analysis. The tool attempts to identify features on pulse waves (such as systolic and diastolic peaks, and the dicrotic notch), and then calculate pulse wave indices from these features (such as the stiffness and reflection indices). This is helpful for research into the pulse wave analysis algorithms.

For instance, perhaps you are interested in whether a particular feature of pulse waves differs between cohorts, or whether a pulse wave index is related to physiological changes. PulseAnalyse provides an initial tool with which to extract features and indices, facilitating such research. It is accompanied by an introductory tutorial, so you can quickly begin using it.

<a name="how_design" />

## How is PulseAnalyse designed?

PulseAnalyse was designed by developing signal processing algorithms on simulated and human pulse waves. It can either take a single pulse wave, or a longer recording, as an input. When providing a longer recording as an input, it can segment the recording into individual pulse waves, assess the quality of each pulse wave, filter the pulse waves to reduce noise, and analyse the pulse waves. PulseAnalyse requires further refinement, and has not yet been thoroughly tested. We hope to perform further testing and refinement in the future.

<a name="where_download" />

## Where can I download the tool?

The tool will be made available [here](https://peterhcharlton.github.io/pulse-analyse/algorithms.html).

<a name="how_more" />

## How can I find out more?

See the [article (in preparation)](https://peterhcharlton.github.io/pwdb/pwdb_article.html) describing the PulseAnalyse tool for an overview of the science behind it.

This Wiki acts as a user manual for PulseAnalyse, providing additional technical details. The rest of the manual can be accessed via the links on the right-hand side.

Additional information is available on the wider [PulseAnalyse project](http://peterhcharlton.github.io/pulse-analyse/) webpages. They contain links to publications describing the use of PulseAnalyse.

<a name="what_not" />

## What does pwdb not do?

As stated in the licence accompanying the source code, PulseAnalyse is not intended to be fit for any purpose. Please see the [licence](https://github.com/peterhcharlton/pwdb/blob/master/LICENSE) for further details.


***