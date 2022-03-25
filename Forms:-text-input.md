* Text inputs allow users to enter information. 
* Text inputs can be accompanied by information pop-ups (naming) and error messages. 
* **Please see the [form template](https://github.com/DTS-STN/DECD-Design-System/wiki/Form-Template) to get started with creating your own forms and error messages.**

# Overview 

* At its core, a text input consists of a label and the input field/text area.
* A text input also consists of an [information icon and accordion](https://github.com/DTS-STN/DECD-Design-System/wiki/Forms:-Information-Accordion) and an [inline error message](https://github.com/DTS-STN/DECD-Design-System/wiki/Forms:-Error-Messages).

### Desktop

![form input](https://github.com/DTS-STN/DECD-Design-System/blob/f42bed8007e84b79bb41a3b22e488d7151020fad/src/assets/wiki_images/Form%20input%20and%20label%20-%20Desktop%20(1).png)

### Mobile

![form input mobile](https://github.com/DTS-STN/DECD-Design-System/blob/f42bed8007e84b79bb41a3b22e488d7151020fad/src/assets/wiki_images/Form%20input%20and%20label%20-%20Mobile.png)


## Labels
There are 2 types of labels.
 
### **1. A label indicating a required input field**

![required label](https://github.com/DTS-STN/DECD-Design-System/blob/6a02a3a470e7132c8461c36fe86b182f2cff08f1/src/assets/wiki_images/Input%20label%20-%20required.png)

### **2. A label indicating an optional input field**

![Optional label](https://github.com/DTS-STN/DECD-Design-System/blob/6a02a3a470e7132c8461c36fe86b182f2cff08f1/src/assets/wiki_images/Input%20label%20-%20optional.png)

## Input fields
There are 2 types of input fields.

### **1. Text input field (one line)**

* For short text inputs that do not go past one line
* For desktop there are 6 widths to choose from
* For mobile there are 2 widths to choose from
* Each variation has a focused/active state as well

**Desktop text input fields**

![browser text input field](https://github.com/DTS-STN/DECD-Design-System/blob/main/src/assets/wiki_images/Text%20input%20fields.png)

**Mobile text input fields**

![mobile text input field](https://github.com/DTS-STN/DECD-Design-System/blob/main/src/assets/wiki_images/Text%20input%20fields%20-%20mobile.png)

### **2. Text area field (more than one line)**

* For longer text inputs that go past one line
* For desktop there are 3 widths to choose from
* For mobile there is 1 width only
* Each variation has a focused/active state as well

**Desktop text area fields**

![browser text area field](https://github.com/DTS-STN/DECD-Design-System/blob/main/src/assets/wiki_images/Text%20area%20fields.png)

**Mobile text area fields**

![mobile text area field](https://github.com/DTS-STN/DECD-Design-System/blob/main/src/assets/wiki_images/Text%20area%20fields%20-%20mobile.png)


# Usage
## When to use
* In forms or dialogs
* Anywhere a user would need to type in information

## How to use

### Labels
* On desktop, labels can span 8 columns long (~60 characters with no spaces) or less, regardless of the width of the input field

### Help text 
* Help text can be used to assist users and should be kept to two sentences or less.

### Input fields
* Select an input field width based on the estimated length of the user's response (the input field width provides a hint to users as to how much text to write) 
    * For desktop input widths spanning 4, 5, or 6 columns, use 2 columns on mobile
    * For desktop input widths spanning 1, 2, or 3 columns, use 1 column on mobile
* When a user needs to write paragraphs of text, use a text area field
* Use one input field (rather than multiple fields) for numbers that have multiple sections (e.g., phone numbers, Social Security Numbers, or credit card numbers) 

### Form layout
* Use a horizontal layout (a single column) for your text input fields so users can read the form in a straight line down the page
    *  The exception to this is when using 2 smaller width input fields that are related to each other, such as credit card expiry date and security code


## Customizing text input fields
### Text inside the input field
* For text fields (one-line fields), the text in the field can be removed by deleting the text, rather than deleting the text layer
* For text areas (multi-line fields), the text in the field can be hidden by changing the text color to white 
    * Don't delete the text, as the size of the input area will decrease as well 
* For text areas, the text field contains 400 characters without spacing - this can be adjusted to your needs by replacing the text with the desired amount of characters

### Colours
* The colours used in the input field component should not be changed (except for the input text changing to white to hide it, as mentioned above)

### Labels
* When adding a label with a long character count, you can break up the text into 2+ lines by hitting the enter key


## Examples

### Desktop

![desktop form example](https://github.com/DTS-STN/DECD-Design-System/blob/f42bed8007e84b79bb41a3b22e488d7151020fad/src/assets/wiki_images/Examples%20-%20desktop%20(2).png)

### Mobile

![mobile form example](https://github.com/DTS-STN/DECD-Design-System/blob/87d10eede0fa508604061401d431bc58a1cfdbb6/src/assets/wiki_images/Examples%20-%20mobile%20(3).png)

## How we created this component - 4A Assessment
We added the text input component to the Extended GC Design library - DECD as it did not exist in the Canada.ca design system. We conducted research on best practices and designed with accessibility at the forefront. 