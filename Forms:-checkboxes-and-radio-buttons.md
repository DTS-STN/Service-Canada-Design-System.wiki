Checkboxes and radio buttons are form controls that help users select an answer to a question.

**Please see the [form template](https://github.com/DTS-STN/DECD-Design-System/wiki/Form-Template) to get started with creating your own forms and error messages.**

# Overview

## Checkboxes
* At its core, a checkbox field consists of a label and the checkbox (selection) options.
* It also consists of an [information icon and accordion](https://github.com/DTS-STN/DECD-Design-System/wiki/Forms:-Information-Accordion) and an [inline error message](https://github.com/DTS-STN/DECD-Design-System/wiki/Forms:-Error-Messages). 

## Radio buttons
* At its core, a radio button consists of a label and the radio button (selection) options.
* It also consists of an [information icon and accordion](https://github.com/DTS-STN/DECD-Design-System/wiki/Forms:-Information-Accordion) and an [inline error message](https://github.com/DTS-STN/DECD-Design-System/wiki/Forms:-Error-Messages). 

## Labels
There are 2 types of labels.
 
### **1. A label indicating a required input field**

![required label](https://github.com/DTS-STN/DECD-Design-System/blob/6a02a3a470e7132c8461c36fe86b182f2cff08f1/src/assets/wiki_images/Input%20label%20-%20required.png)


### **2. A label indicating an optional input field**

![Optional label](https://github.com/DTS-STN/DECD-Design-System/blob/6a02a3a470e7132c8461c36fe86b182f2cff08f1/src/assets/wiki_images/Input%20label%20-%20optional.png)


# Usage 

## When to use
* In forms 
* Anywhere a user would need to select one option (radio buttons) or multiple options (checkboxes) from a list of options. 
* A checkbox can be used when there is only one option to choose from (ex: agree to the terms an conditions, turning on a setting).
* Only use radio button when there are 7 or fewer options for the user to choose from. If there are more than 7 consider asking more questions to filter down the results or use a dropdown form field. 

## When not to use
* See the [Canada.ca guidelines](https://design.canada.ca/common-design-patterns/checkboxes-radio-buttons.html) for when not to use

## How to use
### Checkboxes
You can use checkboxes if there are more than 7 options for the user to choose from but this is not recommended. If there are more than 7 options: 
* Consider asking more questions to filter down the number of options; OR
* If it is not possible to filter down the number of option, categorize the options to make it easier for users to scan and choose their desired answers. 

### Labels and options
* On desktop, text for labels and options (per checkbox/radio button) can span 8 columns long (~60 characters with no spaces) or less
    * After 8 columns, press enter to break the text into 2 lines

## Customizing checkbox and radio button fields
* For radio buttons he maximum amount of options you can provide is 7.
    * Remove any additional options if you need less than this amount
* Colours and styles should not be changed

# Related components
[Dropdown from field](https://github.com/DTS-STN/DECD-Design-System/wiki/Forms:-dropdown-form-field)

# How we created this component- 4A assessment 
We altered checkboxes and radio buttons slightly from the canada.ca design system to match our other form elements such as text input fields. We also do not distinguish between larger checkboxes for forms and smaller checkboxes (tickboxes) for single items that can be checked, such as for confirmations. This was to maintain consistency within our forms.