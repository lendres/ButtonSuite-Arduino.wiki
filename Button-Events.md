# Introduction
The ButtonSuite breaks a button press sequence down into various events in the _ButtonBase::update()_ function.  Below is a guide to help visualize when each of these events occurs.

There are two main types of button presses, short presses and long presses.  They are divided by the __longPressInterval_

<p align="center">
<img src="https://github.com/lendres/ButtonSuite-Arduino/blob/4c6ef05d7ca41c5e0d6876e4819d40d4cf63777d/documentation/Button%20Event%20Legend.png" width="450" alt="Button sequence legend.">
</p>

<p align="center">
<img src="https://github.com/lendres/ButtonSuite-Arduino/blob/4c6ef05d7ca41c5e0d6876e4819d40d4cf63777d/documentation/Short%20Press%20Sequence.png" width="450" alt="Short press button sequence.">
</p>

<p align="center">
<img src="https://github.com/lendres/ButtonSuite-Arduino/blob/4c6ef05d7ca41c5e0d6876e4819d40d4cf63777d/documentation/Long%20Press%20Sequence.png" width="450" alt="Long press button sequence.">
</p>