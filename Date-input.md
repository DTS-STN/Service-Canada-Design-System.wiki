Use a [date picker](https://www.figma.com/file/YFz6bzcX1DSAQfu4BSfm6G/Extended-GC-Design-Library---DECD?node-id=6681%3A23136) to allow a user to input a date.

# Overview

## Date picker
![text input field](https://github.com/DTS-STN/DECD-Design-System/pull/310/commits/c66551065812d30c7a7624bf70927244397dddee#diff-f8748ab54a0a548b67c96339157825d23732f1de471a4cfb008403f179165a0d)

# Usage 

### When to use 
* Use a [date picker](https://www.figma.com/file/YFz6bzcX1DSAQfu4BSfm6G/Extended-GC-Design-Library---DECD?node-id=6681%3A23136) for date inputs that are familiar to the users (example: birthday) or far away from the present date.

### How to use
* Always include help text that shows the format required. 

# How we created this component 
The date picker was added to the Extended GC Design library - DECD based on best practice research, as it did not exist in the Canada.ca design system. 

An alternative is the [WET calendar date picker](https://wet-boew.github.io/wet-boew-legacy/v3.0/demos/datepicker/datepicker-en.html). However, note that calendar date pickers should only be used to select dates close to the present time (within the same year). They can be frustrating for users who choose dates far in advance because they require too much navigation to get to the desired input; for these users, it would be faster to simply type the year.  


