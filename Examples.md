# Examples

This page provides a range of examples to allow users to quickly start using PulseAnalyse, and also to demonstrate its functionality.

## 1) Analysing a single pulse wave

In this example PulseAnalyse is used to analyse a single pulse wave (corresponding to one heart beat): it identifies the fiducial points, and calculates pulse wave indices. The results are shown in the plot below:

![image](https://user-images.githubusercontent.com/9865941/60646997-9530c480-9e34-11e9-92d9-6bb698c6194c.png)

### Running the example

To run the example:
* [download PulseAnalyse](https://peterhcharlton.github.io/pulse-analyse/download.html)
* Open *PulseAnalyse.m* in Matlab &reg;
* Run PulseAnalyse

This will produce two plots showing the identification of fiducial points on the pulse wave, and the pulse wave indices measured from the fiducial points:

Fiducial Points            |  Pulse Wave Indices
:-------------------------:|:-------------------------:
![](https://user-images.githubusercontent.com/9865941/60661528-ff0b9700-9e51-11e9-8501-ae4802a76155.png)  |  ![](https://user-images.githubusercontent.com/9865941/60661539-0632a500-9e52-11e9-9d51-bb04845c3440.png)

In order to recreate the plot of a single pulse wave shown above, you will need to use the following command:

`` options.plot_pw_only = 1; PulseAnalyse([], options); ``

### Understanding the results

Referring to the plot of a single pulse wave: Here, the red circles show three fiducial points on the pulse wave:
* *s*: the systolic peak
* *dia*: the diastolic peak
* *dic*: the approximate location of the dicrotic notch

In addition, five pulse wave indices have been calculated:
* *CT*: the crest time
* *&Delta;T*: the time between systolic and diastolic peaks
* *Systole*: the approximate duration of systole
* *Diastole*: the approximate duration of diastole
* *RI*: the amplitude of the diastolic peak, which is used to calculate the reflection index.

### Context

The data used in this example is taken from the [PPG Diary Project](https://peterhcharlton.github.io/ppg-diary/index.html). It is a recording of a single pulse wave, measured using photoplethysmography (the technology used in pulse oximeters) at the thumb whilst the subject was asleep. It is representative of a healthy subject.

### Taking it further

You could extend this by:

* Plotting the systolic and diastolic areas:

``` options.plot_areas = 1; options.plot_pw_only = 1; PulseAnalyse([], options); ```

* Saving the figures (you will need to replace the *save_folder* path in this command with your own):

``` options.save_file = 'single_pw_example'; options.plot_pw_only = 1; options.save_folder = '/Users/petercharlton/Desktop/temp/'; PulseAnalyse([], options); ```


## 2) Analysing a 1-minute recording

In this example PulseAnalyse is used to analyse a pulse wave recording lasting for one minute: it identifies the fiducial points, and calculates pulse wave indices. The results are shown in the plot below:

![image](https://user-images.githubusercontent.com/9865941/60646997-9530c480-9e34-11e9-92d9-6bb698c6194c.png)

### Running the example

To run the example:
* [download PulseAnalyse](https://peterhcharlton.github.io/pulse-analyse/download.html)
* Open *PulseAnalyse.m* in Matlab &reg;
* Run PulseAnalyse

This will produce two plots showing the identification of fiducial points on the pulse wave, and the pulse wave indices measured from the fiducial points:

Fiducial Points            |  Pulse Wave Indices
:-------------------------:|:-------------------------:
![](https://user-images.githubusercontent.com/9865941/60661528-ff0b9700-9e51-11e9-8501-ae4802a76155.png)  |  ![](https://user-images.githubusercontent.com/9865941/60661539-0632a500-9e52-11e9-9d51-bb04845c3440.png)

In order to recreate the plot of a single pulse wave shown above, you will need to use the following command:

`` options.plot_pw_only = 1; PulseAnalyse([], options); ``

### Understanding the results

Referring to the plot of a single pulse wave: Here, the red circles show three fiducial points on the pulse wave:
* *s*: the systolic peak
* *dia*: the diastolic peak
* *dic*: the approximate location of the dicrotic notch

In addition, five pulse wave indices have been calculated:
* *CT*: the crest time
* *&Delta;T*: the time between systolic and diastolic peaks
* *Systole*: the approximate duration of systole
* *Diastole*: the approximate duration of diastole
* *RI*: the amplitude of the diastolic peak, which is used to calculate the reflection index.

### Context

The data used in this example is taken from the [PPG Diary Project](https://peterhcharlton.github.io/ppg-diary/index.html). It is a recording of a single pulse wave, measured using photoplethysmography (the technology used in pulse oximeters) at the thumb whilst the subject was asleep. It is representative of a healthy subject.

### Taking it further

You could extend this by:
* Plotting the systolic and diastolic areas:

``` options.plot_areas = 1; options.plot_pw_only = 1; PulseAnalyse([], options); ```

## Analysing an hour-long recording

## Calculating indices which require a subject's height

## Calculating indices from pressure pulse waves

