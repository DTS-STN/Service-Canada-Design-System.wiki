Text inputs allow users to enter information.

# Overview 

A text input consists of a label and the input field.

![form input](https://github.com/DTS-STN/DECD-Design-System/blob/main/src/assets/wiki_images/Form%20input%20and%20label%20-%20Desktop.png)

## Labels
There are 2 types of labels.
 
### **1. A label indicating a required input field**

![required input label](https://github.com/DTS-STN/DECD-Design-System/blob/main/src/assets/wiki_images/Type%3DRequired.png)

### **2. A label indicating an optional input field**

![optional input label](https://github.com/DTS-STN/DECD-Design-System/blob/main/src/assets/wiki_images/Type%3DOptional.png)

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
* For desktop there are 6 widths to choose from
* For mobile there are 2 widths to choose from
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
* Labels can span 8 columns long (~60 characters with no spaces) or less, regardless of the width of the input field
* Select an input field width based on the estimated length of the user's response (the input field width provides a hint to users as to how much text to write) 
    * For desktop input widths spanning 4, 5, or 6 columns, use 1 column on mobile
    * For desktop input widths spanning 1, 2, or 3 columns, use 2 columns on mobile
* When a user needs to write paragraphs of text, use a text area field
* Use one input field (rather than multiple fields) for numbers that have multiple sections (e.g., phone numbers, Social Security Numbers, or credit card numbers) 
* 

## Customizing cards
### Content/sections
* The card content can be customized to your needs by removing sections that are not needed (e.g., if you don't need a label, remove the label layer in the component)
* For cards with no title link, use either the divider line or an image/illustration, not both

### Card width
* Card width can be customized to your needs by dragging the component in or out to increase or decrease the width
  * Ensure you are using the [grid system](https://github.com/DTS-STN/DECD-Design-System/wiki/Grids--Responsive-breakpoints) to size your cards
  * Use a maximum of 3 cards per row for desktop designs
  * See the below examples for more information 

### Colours
* The colours used in the card component should not be changed 

### Labels
* When adding a label with a long character count, ensure you have at least 24px of white space between the left side of the label and the left edge of the card by breaking the text into 2 lines.


## Examples

### Desktop

### Mobile


## Accessibility
When developing a page that uses cards, update the heading level based on the content of your page to make sure card headings are in the correct order. For more information on Headings, view the [typography section](https://github.com/DTS-STN/DECD-Design-System/wiki/Typography).

## How we created this component - 4A Assessment
We added the cards component to the Extended GC Design library - DECD as it did not exist in the Canada.ca design system. We started with the [Context-specific features pattern](https://design.canada.ca/common-design-patterns/feature-tiles.html) from the Canada.ca design system, which is the only card-type component. Based on our teams needs, we added in relevant sections to the card component as needed.