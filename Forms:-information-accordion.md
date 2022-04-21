An information accordion is used to provide users more information, help or details when filling out a form field. 

**Please see the [form template](https://github.com/DTS-STN/DECD-Design-System/wiki/Form-Template) to get started with creating your own forms and error messages.**

# Overview

## Closed
![Closed accordion](https://github.com/DTS-STN/DECD-Design-System/blob/cbb11882cfb8053de7158c79af68789a700c20df/src/assets/wiki_images/Accordion%20closed.png)

## Expanded
![Expanded accordion](https://github.com/DTS-STN/DECD-Design-System/blob/cbb11882cfb8053de7158c79af68789a700c20df/src/assets/wiki_images/Accordion%20open.png)

# Usage 
## When to use 
* Use the information accordion when users may need more details or help answering a form input. For example: explaining where to find a piece of information on their identification. 
* If a field input must meet certain criteria you can include it in the information expander. For example: password requirements. 

## When not to use
* Do not use the form information accordion in other components. 
* Do not use the information expander to supply additional content within the form. Only provide details about the form field. 

## How to use 
* Only use one information expander per form field. 
* Keep the information expander content to less than 100 characters.
* Provide a link if more information is required.  

## Customizing the information accordion
* For information text with a long character count, you can break up the text into 2+ lines by hitting the enter key.
* Otherwise, information accordions should not be changed - please maintain style and colours. 

# Related Components 
[Expand and collapse](https://github.com/DTS-STN/DECD-Design-System/wiki/Expand-and-collapse)

[Consequential callout](https://github.com/DTS-STN/DECD-Design-System/wiki/Content-guidance:-consequential-callout)

# How we created this component- 4A assessment
We added this component to the Extended GC Design Library - DECD as it did not exist in the canada.ca design system or in the Core GC Design Library. We modelled it off of the behaviour of existing forms in Service Canada. As it does not function on hover, it is accessible on mobile as well. 