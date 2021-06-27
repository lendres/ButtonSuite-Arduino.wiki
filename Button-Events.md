# Introduction
The ButtonSuite breaks a button press sequence down into various events in the _ButtonBase::update()_ function.  Below is a guide to help visualize when each of these events occurs.

There are two main types of button presses, short presses and long presses.  They are divided by the __longPressInterval_ member in _ButtonBase_.  If a derived class wants to use long press functionality, they should expose a function to set the long press interval.

The following image is a legend for the other figures.
<p align="center">
<img src="https://github.com/lendres/ButtonSuite-Arduino/blob/4c6ef05d7ca41c5e0d6876e4819d40d4cf63777d/documentation/Button%20Event%20Legend.png" width="200" alt="Button sequence legend.">
</p>

## Short Press Sequence
The following is the sequence of events detected during short presses of a button.
<p align="center">
<img src="https://github.com/lendres/ButtonSuite-Arduino/blob/4c6ef05d7ca41c5e0d6876e4819d40d4cf63777d/documentation/Short%20Press%20Sequence.png" width="650" alt="Short press button sequence.">
</p>

## Long Press Sequence
The following is the sequence of events detected during long presses of a button.  Note that after a button is pressed down, there is an interval where _ISSHORTPRESSED_ is returned.  This is because it cannot be determined at this point that a long press is intended.  Only once the long press interval has expired is _ISLONGPRESSED_ returned.
<p align="center">
<img src="https://github.com/lendres/ButtonSuite-Arduino/blob/4c6ef05d7ca41c5e0d6876e4819d40d4cf63777d/documentation/Long%20Press%20Sequence.png" width="650" alt="Long press button sequence.">
</p>