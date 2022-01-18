# Documentation
When documenting styles, the following sections should be included:

1. **4A Assessment** - Provide an overview of what exists in the Canada.ca Design System and Core GC Design Library, and what the DECD Design System proposes to accept, alter, augment, or add. Include a link to our research document in SharePoint, if applicable.
2. **Usage** - Provide instruction on "when to use", "how to use", and "what to avoid" (if exists on Canada.ca, make a reference and provide a link)
3. **Details** - When altering, augmenting, or adding, provide a visual example via screenshot

Provide links to references, research, and libraries where possible

***
# Brand - _Current_

Based on feedback from stakeholders and subject matter experts, the DECD Design System will have minimal divergence from the existing Canada.ca Design System. 

Instead, we will leverage existing components, templates and guidelines as much as possible, while looking for opportunities to… 
> 1. Alter the designs if required by device support, usability test results or to improve inclusivity 
> 2. Augment the designs when a Digital Centre requirement or Design System best practice demands 
> 3. Add new components and templates as required 

In all cases, the DECD Design System team will work closely with the Canada.ca Design System stakeholders and caretakers to integrate work back for the benefit of all GoC department. 

* We will continue to develop Figma and React/Tailwind component libraries for the benefit of DECD experience designers and developers, while working to harmonize the Canada.ca and My Service Canada Account user experiences.

* We will look for opportunities to build upon the existing Canada.ca Design System documentation (in the open) and to share our code as open-source 

* We will work with the cross-departmental group looking to develop a GoC Design System based on the Canada.ca foundation 

The benefits of this approach, include:
* Comprehensive documentation on existing components
* Extensive usage on Canada.ca and many other GoC websites and experiences 
* Reuse of prior work will reduce effort and schedule  
* Reduced impact of concurrent design 
* Existing design components adhere to governing standards 
* Users moving to and from Canada.ca and other GOC sites using the components should have a very uniform experience 
* Government of Canda brand is easy to understand 
* Already used by CDTS for .Net and Java development components 
* Opportunity to contribute new components back to Canada.ca/GDS for the greater good 

***
# Colour - _Current_

## 4A - Alter & Augment
We imported the [Core GC Design Library](https://www.figma.com/file/TodbPq5LF1G6l1E3Kx2qPP/GC-Design-Library?node-id=1026%3A11668) colours into the [Extended GC Design Library - DECD](https://www.figma.com/file/YFz6bzcX1DSAQfu4BSfm6G/Design-System-Extended?node-id=4%3A343), then **altered** them by replacing the "functional names" with generic colour names. We also **augmented** the existing colours by including new shades. The full list of colours were grouped under multi- vs specific-use scenarios, which provides flexibility to future product designers.

[Research Doc - Colour](https://014gc.sharepoint.com/:w:/r/sites/DECD/DFFA%20Document%20Library/Design%20System/Design%20System%20Doc/A013_Colour.docx?d=w5db1060b30e0481ca05d5fe771507e08&csf=1&web=1&e=IK5e4X)

## Usage
Start by checking out the [Canada.ca design system](https://design.canada.ca/styles/colours.html) guidance on using colours. 
There are two colour palettes in the Extended GC Design Library - DECD: a multi-use colour palette and specific-use only colour palette. **Multi-use colours can be used for components or styles that have flexible colour guidelines (e.g., a background colour). Specific-use only colours can only be used in the component highlighted in the colour mapping below (e.g., red 50 can only be used for a danger button in its default state).** 


## Details
The full colours list can be found in the [DECD Design System Extended Figma Library](https://www.figma.com/file/YFz6bzcX1DSAQfu4BSfm6G/Design-System-Extended?node-id=284%3A41)

Below is a mapping of the new generic colour names that are used in the Extended GC Design Library - DECD to the functional names in the Core GC Design Library. **For specific-use only colours the Design system core name (third label for each colour) in the mapping is the use case for each colour.**

> ![Colour mapping anatomy](https://github.com/DTS-STN/DECD-Design-System/blob/master/src/assets/wiki_images/Colour%20Anatomy-%20Updated.PNG)
> ![Colour mapping ](https://github.com/DTS-STN/DECD-Design-System/blob/master/src/assets/wiki_images/Colours%20v3%20Mapping-%20cropped.png)


***
# Grids / Responsive Breakpoints - _Current_

## 4A - Augment
We **augmented** the Canada.ca design system [existing layout guidance](https://design.canada.ca/styles/layouts.html) with grids for tablets and phones, as well as additional details around column sizes. All grid layouts use Bootstrap 3 grids (same as the GCDS).

## Usage
Start by checking out the [Canada.ca design system](https://design.canada.ca/styles/layouts.html) for guidance on layouts. 
The full grid layouts (including the additional tablet and phone layouts) can be found in the [Extended GC Design Library - DECD.] (https://www.figma.com/file/YFz6bzcX1DSAQfu4BSfm6G/Design-System-Extended?node-id=198%3A480).

## Details

* Gutter: 15px on each side of a column (so 30px between columns).
* Column: Guides what the content aligns to.

**Desktop Grid**
When designing for desktop, use a **Figma artboard size width of 1440px**, with a **max content width of 1140px**

![](https://github.com/DTS-STN/DECD-Design-System/blob/master/src/assets/wiki_images/Desktop%20grid%20-%201440px%20wide.png)


**Tablet Grid**
When designing for tablet, use a **Figma artboard size width of 768px**, with a **max content width of 720px**

![](https://github.com/DTS-STN/DECD-Design-System/blob/master/src/assets/wiki_images/Tablet%20grid%20-%20768px%20wide.png)

**Phone Grid**
When designing for phone, use a **Figma artboard size width of 320px**, with a **max content width of 290px**

![](https://github.com/DTS-STN/DECD-Design-System/blob/master/src/assets/wiki_images/Phone%20grid%20-%20320px%20wide.png)



***
# Typography - _Current_

## 4A - Augment & Add
We imported headings and body text details from the [Core GC Design Library](https://www.figma.com/file/TodbPq5LF1G6l1E3Kx2qPP/GC-Design-Library?node-id=1026%3A11668) into the [Extended GC Design Library - DECD](https://www.figma.com/file/YFz6bzcX1DSAQfu4BSfm6G/Design-System-Extended?node-id=4%3A343), then **augmented** the styles with missing line heights, and **added** a new "display" typeface.

[Research Doc - Type](https://014gc.sharepoint.com/:w:/r/sites/DECD/DFFA%20Document%20Library/Design%20System/Design%20System%20Doc/A014_Type.docx?d=wca18bdfa299640a78f12b547247a5215&csf=1&web=1&e=V97U6r)

## Usage
Start by checking out the general pattern and style guidance on "how and when to use page titles and headings" from the [Canada.ca Content Style Guide](https://www.canada.ca/en/treasury-board-secretariat/services/government-communications/canada-content-style-guide.html#wp5-1). 

**It is important that Headings follow the heading hierarchy, in order from H1 (most important) to H6 (least important). Skipping a heading level should be avoided, and there can only be one "Heading 1" per page.** For more information visit [WCAG.](https://www.w3.org/WAI/tutorials/page-structure/headings/)

**Note that Heading 1 always contains a red ruler underline. This is a component in our library and the documentation can be found [here.](https://github.com/DTS-STN/DECD-Design-System/wiki/3---Components#heading-1---preview)** 

**Headings and body text should use the colour style Grey100, which is our darkest grey. **

There are two type sets: one for desktop and tablet and one for small devices. 

### Desktop and tablet

When designing for desktop and tablet use the type sizing and line height below.  


> ![Display and headings](https://github.com/DTS-STN/DECD-Design-System/blob/master/src/assets/wiki_images/Desktop%20display%20and%20headings.PNG)

> ![Body Text](https://github.com/DTS-STN/DECD-Design-System/blob/master/src/assets/wiki_images/Body%20Updated.PNG)



### Small devices

When designing for small devices use the type sizing and line height below. 

> ![mobile display face and headings](https://github.com/DTS-STN/DECD-Design-System/blob/master/src/assets/wiki_images/Mobile%20display%20and%20headings.PNG)

> ![Body Text](https://github.com/DTS-STN/DECD-Design-System/blob/master/src/assets/wiki_images/Body%20Updated.PNG)

## Details

The full typography list can be found in the [DECD Design System Extended Figma Library](https://www.figma.com/file/YFz6bzcX1DSAQfu4BSfm6G/Design-System-Extended?node-id=0%3A1)

***
# Images - _Current_

## 4A - Augment
We **augmented** the existing guidance with details on where to find images, and how to better select for diversity, inclusion, and accessibility. 

[Research Doc - Images](https://014gc.sharepoint.com/:w:/r/sites/DECD/DFFA%20Document%20Library/Design%20System/Design%20System%20Doc/A027_Images.docx?d=w6219cdee75eb4c9c9a8bc5b0f6e15a06&csf=1&web=1&e=LZh9q0)

### Libraries
DECD has an account with [Freepik](https://www.freepik.com/) to access stock images. Please contact Sidra Mahmood to access the premium content.  

Additionally, the following libraries provide more inclusive photo sets with free, creative commons licenses:
* [Nappy](http://nappy.co/ )
* [Pexels](https://www.pexels.com/ )
* [Vice - Gender Photos](https://genderphotos.vice.com/ )
* [Jopwell Collection](https://jopwell.pixieset.com/thejopwellcollection/ )

### Usage 
Guidance on [patterns](https://design.canada.ca/common-design-patterns/images.html) and [styles](https://www.canada.ca/en/treasury-board-secretariat/services/government-communications/canada-content-style-guide.html#toc10), including how and when to use images can be found in the [Canada.ca design system](https://www.canada.ca/en/government/about/design-system.html).

### Details
Guidance on selecting images for Diversity, Inclusion, and Accessibility can be found below:

> **Connection**
> * Have more than one person in an image 
> * Include realistic diversity: use authentic and genuine imagery, which is best conveyed using real people being themselves, that reflect everyday life, not actors hired to play a part 
> * Create a visible relationship between people that is positive 

> **Openness**
> * Include people with disabilities 
> * Feature non-traditional dimensions of diversity like people with larger bodies 
> * Include unique subsets of diverse populations 
> * Have people with intersectionality in diversity 

> **Balance**
> * Everyone is featured with the same prominence 
> * Ensure multiple dimensions of diversity are represented in an image 
> * Represent the spectrum of people that your potential customer base could be 


**1. Setting and Environment**

> When choosing images, the context is as important as the focus of the person(s) or object(s).  

> Consider the portrayal of a senior’s experience. The first photo implies a sedentary lifestyle and loss of mobility, not only by the focus on the game, but also the setting. The second photo is fully of action and life, which is reinforced by the context. 

> **IMAGE 1 (Do Not Use)** Playing games in doors. Dark room. Seated with wheelchair and walker clearly visible.
>  
> ![Old retired husband and wife enjoying chess game](https://image.freepik.com/free-photo/old-retired-husband-wife-enjoying-chess-game_482257-10105.jpg)

> <a href="https://www.freepik.com/photos/people">People photo created by DCStudio - www.freepik.com</a>

> **IMAGE 2 (Good To Use)** Exercising outdoors. Bright lighting. Green colour symbolizing life and vitality.
>  
> ![Group of senior friends jogging together in a park Free Photo](https://image.freepik.com/free-photo/group-senior-friends-jogging-together-park_53876-46873.jpg)

> <a href="https://www.freepik.com/photos/health">Health photo created by rawpixel.com - www.freepik.com</a>

**2. Products and services for everyone**

> At some point, it becomes impossible to include the full diversity of people that may use your product or service offering. To avoid excluding important individuals or groups, it may be better to select images that don’t include people at all. 

> Consider the suggestion of technology to enhance connection within a virtual environment. The first photo implies that it is mainly for those who have physical disabilities, while the photo of second implies active movement is required. Instead, better to focus on the technology itself, and show the games and environments from the inside view of what the individuals will experience. 

> **IMAGE 1 (Do Not Use)** Use of technology to overcome physical disabilities

> ![Retired woman using vr glasses and nurse assisting](https://image.freepik.com/free-photo/retired-woman-using-vr-glasses-nurse-assisting_482257-19566.jpg)

> <a href="https://www.freepik.com/photos/people">People photo created by DCStudio - www.freepik.com</a>

> **IMAGE 2 (Good To Use)** Use of technology to explore new experiences

> ![Photo of virtual reality glasses on office table](https://image.freepik.com/free-photo/photo-virtual-reality-glasses-office-table_1163-4349.jpg)

> <a href="https://www.freepik.com/photos/business">Business photo created by yanalya - www.freepik.com</a>

**3. Text size, placement, and contrast **

> If you feel it is necessary to include text on top of images, ensure compliance with WCAG guidelines by adjusting the size, placement, and contrast. Simple tools can be used to test for visibility (e.g. http://www.brandwood.com/a11y/)   

**4. Check your own biases**

> When selecting images for your site, remember to ask yourself: 

> * Who is missing or excluded?  
> * Can any photos be swapped out for a different type of person? 
> * Would I want to be portrayed this way? If this was a photo of me or someone I love, would I be okay with how they are represented? 
> * Are any stereotypes being perpetuated in the photo I am using? Am I depicting someone in the role our culture typically puts them in or making a more unexpected choice?  
> * Can everyone who might view the photo see someone like themselves represented in it? 

> Consider the portrayal of a senior’s friend group. The first photo does a good job of showing mixed races. The second photo additional shows that people can have friends of all ages and body types. 

> **IMAGE 1 (Do Not Use)** Same age, Same race

> ![Modern seniors taking picture of themselves](https://image.freepik.com/free-photo/modern-seniors-taking-picture-themselves_1098-13089.jpg)

> <a href="https://www.freepik.com/photos/coffee">Coffee photo created by pressfoto - www.freepik.com</a>

> **IMAGE 2 (Good To Use)** Mixed race, age, and abilities

> ![Group of friends meeting after work](https://image.freepik.com/free-photo/group-friends-meeting-after-work_53876-146044.jpg)

> <a href="https://www.freepik.com/photos/people">People photo created by rawpixel.com - www.freepik.com</a>

***
# Icons - _Draft_

## 4A - Augment
We **augmented** the Canada.ca Design System with best practices for icons and imported icons from the [Core GC Design Library](https://www.figma.com/file/TodbPq5LF1G6l1E3Kx2qPP/GC-Design-Library?node-id=0%3A1). We also **augmented** these icons by including a set of general use icons that are ready to be used in buttons, forms, etc.

[Research Doc - Icons](https://014gc.sharepoint.com/:w:/r/sites/DECD/DFFA%20Document%20Library/Design%20System/Design%20System%20Doc/A028_Icons.docx?d=w0aad02e417d44409b0ba0fa5a1e41918&csf=1&web=1&e=PZakRh)

## Usage
Start by checking out the general pattern and guidance on when to use icons from the [Canada.ca design system](https://design.canada.ca/common-design-patterns/icons.html) and refer to the [Extended GC Design Library - DECD](https://www.figma.com/file/YFz6bzcX1DSAQfu4BSfm6G/Design-System-Extended?node-id=111%3A10) for more information on icons.

When **formatting** an icon: 
* place the icon in line with its associated text label and center align icons. 
* match the icon colour to the text it is next to. 
* use solid colours only. 

When **sizing** an icon:
* **General Use Icons** - Scale icon frames to be 20px X 20px to use for buttons, form fields, external or email links, and links to non-HTML files. 

![General Icons](https://github.com/DTS-STN/DECD-Design-System/blob/master/src/assets/wiki_images/General%20Icons-%20no%20title.png)

* **Alert Icons** - Scales icon frames to 26px X 26px for alert icons.

![Alert Icons](https://github.com/DTS-STN/DECD-Design-System/blob/master/src/assets/wiki_images/Alert%20icons-%20no%20title.png)

* **Social Media** - Scale Social Media icon frames to 32px X 32px for "share this page" buttons and scale Social Media icon frames to 44px X 44px for social media feeds. 

![Social Media Icons](https://github.com/DTS-STN/DECD-Design-System/blob/master/src/assets/wiki_images/Social%20media%20icons-%20no%20title.png)

## Details
For inclusivity purposes:
* ensure icons are always accompanied by a visible text label.
* avoid using icons with conflicting meanings.




***
# Illustrations - _Current_

## 4A - Augment
We **augmented** the Canada.ca Design System and Style Guide with best practices for illustrations, and a list of libraries to find stock illustrations.

[Research Doc - Illustrations](https://014gc.sharepoint.com/:w:/r/sites/DECD/DFFA%20Document%20Library/Design%20System/Design%20System%20Doc/A026_Illustrations.docx?d=weaa3e837a6294701a4c33908443bd838&csf=1&web=1&e=80suT2)

## Libraries
DECD has an account with [Freepik](https://www.freepik.com/) to access stock illustrations. Please contact Sidra Mahmood to access the premium content.  

> Additionally, the following libraries provide more inclusive illustration sets with free, creative commons licenses:
> * [Ouch!](https://icons8.com/ouch)
> * [Absurd](https://absurd.design/illustrations.html)
> * [Stubborn](https://genderphotos.vice.com/)
> * [Whoosh](https://www.ls.graphics/whoosh)
> * [Charco Illustrations](https://www.karthiksrinivas.in/charco)
> * [Humaaans](https://www.humaaans.com/)
> * [UnDraw](https://undraw.co/illustrations)

### Usage
Start by checking out the general [pattern for images](https://design.canada.ca/common-design-patterns/images.html) and [style](https://www.canada.ca/en/treasury-board-secretariat/services/government-communications/canada-content-style-guide.html#toc10) guidance from the [Canada.ca design system](https://www.canada.ca/en/government/about/design-system.html).  

**Illustrations Over Images**

> In many instances, Illustrations should be used over images in certain circumstances:
> * When looking to provide visual context/tell a story
> * To add a personal feel to your images
> * Data representation (charts/graphs)

> There are also certain cases, where it is not advisable to use illustrations:
> * Authenticity
> * Endorsement

### When To Use

**1. Visual Context**

> An illustration can be used for Storytelling or to provide context. At times words will not be enough to provide context for what you need to pass on to the user, and an image may not be readily available or will have to be heavily modified. Instead an illustration will help in conveying the whole context. 

> ![Modern diverse group of people](https://image.freepik.com/free-vector/multicultural-people-standing-together_74855-6583.jpg)

> <a href="https://www.freepik.com/search?dates=any&demographic=any-people&format=search&page=1&query=diversity&sort=popular">Multicultural people standing together illustration created by pch.vector - www.freepik.com</a>

> This illustration shows many people of various interests from various backgrounds. This specific illustration conveys that what we are doing is for all. The illustration is also able to convey the mood or feelings of the individual as well to the viewer as noted by the little symbols (sunshine, music note, heart etc) above the illustrated people.

**2. Personal Feel**

> Illustrations work well if you want to convey a sense of uniqueness or brand to the user. This could include characters, colours, designs that could be associated to your brand that would otherwise be difficult to find in a specific image.

> ![Branding feel](https://image.freepik.com/free-psd/stationery-branding-mockup-scene-creator_165789-248.jpg)

> <a href="https://www.freepik.com/search?dates=any&demographic=any-people&format=search&page=1&query=brand&sort=popular">Branding illustration created by Freepix - www.freepik.com</a>

> This illustration is for a stationary brand called Simple. From the illustration this brand focuses on gray/greens and browns (earthy tones) for it's colours. It also shows many screens meaning that this brand's app can be accessed from multiple devices at once. This Illustration has more of a real feel to help sell the stationary 

**3. Graphs and Charts**

> Illustrations are used for charts and graphs to depict the data you are representing.
> ![Graphs](https://image.freepik.com/free-vector/two-infographic-charts_1057-287.jpg)

> <a href="https://www.freepik.com/search?format=search&page=1&query=graphs%20charts">Branding illustration created by Ibrandify - www.freepik.com</a>

> The above charts are two examples of data depicting money spent over the year and where it was spent. This helps identify to the user that this person/company's spending habits over the year.

### When not to use

**1. Authenticity and Endorsement**

> If the goal is to look authentic and/or to endorse a product, then an illustration may not be the best choice. If you are trying to sell a sports drink. A character of an athlete enjoying your sports drink will have less impact than a photo of the real life athlete enjoying your sports drink.

> ![Drink](https://image.freepik.com/free-photo/attractive-slim-woman-doing-sport-exercises-morning-sunrise-beach-sports-wear-thirsty-drinking-water-bottle-healthy-lifestyle-listening-music-wireless-earphones-feeling-hot_285396-5565.jpg)

> <a href="https://www.freepik.com/search?dates=any&demographic=any-people&format=search&page=1&query=sports%20drink&sort=popular">Drinking photo created by marymarkevich - www.freepik.com</a>

> ![Illustration Drink](https://image.freepik.com/free-vector/young-man-woman-drinking-water-orange-juice-very-hot-summer-days_10045-403.jpg)

> <a href="https://www.freepik.com/search?dates=any&demographic=any-people&format=search&page=1&query=sports%20drink&sort=popular">Drinking illustration created by syarifahbit- www.freepik.com</a>

> Although both of these images have people drinking, the first one conveys a sense of authenticity and endorsement for the drink that the woman is holding. This is because one can relate to the realism of the photo. The second one, although does provide two people drinking, does not convey the same level of realism or endorsement. If the goal is to tell a story that the people are drinking then the second one works well. If the goal is to sell the water bottle or the drink, then the first image would work better for the product.

### Best Practices
Here are some best practices when selecting or creating illustrations:
* Reusable Assets
* Colours
* Accessibility
* Charts and Graphs

**1. Reusable Assets**

> It is a good practice to make or use reusable assets especially if you intend that there will many illustrations that you will be using over your site. This will allow the building of a library so that as you have/create more illustrations, they are easier to maintain or create new ones based on the assets you have. 

**2. Colours**

> There are some best practices for how to use colours in illustrations
> * 2-4 (max) colours used
> * If using complementary colours, ensure that they are not jarring to the eye (contrast ratios)
> * Stick to analogus colours if possible (colours next to each other on the colour wheel)
> * Using complimentary and analogus colours in the same illustration can add with detail/depth
> * Uses hues within a colour instead of resorting to different colours automatically

> ![Colour wheel](https://image.freepik.com/free-vector/color-theory-poster_1284-24503.jpg)

> <a href="https://www.freepik.com/search?dates=any&demographic=any-people&format=search&page=1&query=Colour%20wheel&sort=popular">Colour wheel vectors created by macrovector- www.freepik.com</a>

**3. Accessibility**

> Ensure that colours (mentioned above), fonts and aspects of the illustration meet the accessibility requirements set. Illustrations should have valid colour contrasts, colour combinations and font sizes at a minimum. Your message may not be conveyed if your illustrations are for more than decoration and are not consumable by some of the users.

**4. Charts and Graphs**

> Colours
> * Use different colours to convey different data items (not just shades of the same colour)
> * Use high contrasts colours
> * Use text and labels to identify elements

> Fonts
> * Avoid display fonts
> * Stick to serif fonts
> * Place labels in easy to read manners

> Axis
> * Use regular intervals
> * Use separate charts if there's a wide range for data points
