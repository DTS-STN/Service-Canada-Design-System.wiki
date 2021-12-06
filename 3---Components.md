# Documentation
When documenting components, the following sections should be included:

1. **4A Assessment** - Provide an overview of what exists in the Canada.ca Design System and GC Figma Design Library, and what the DECD Design System proposes to accept, alter, augment, or add.
2. **Anatomy** - Show a picture of the ‘empty’ component and explain the elements that make it up. Indicate any interactivity. 
3. **Usage** - Provide instruction on "when to use", "how to use", and "what to avoid" (if exists on Canada.ca, make a reference and provide a link)
4. **Sample** - When possible, show a live version of the component with sample data
5. **Related** - When possible, describe related components

Provide links to references, research, and libraries where possible

***
# Grids / Responsive Breakpoints - _Preview_

### 4A - Add
**Added** grids, as they did not exist in the GC Design Library. Component can be found in the [DECD Design System Extended Figma Library](https://www.figma.com/file/YFz6bzcX1DSAQfu4BSfm6G/Design-System-Extended?node-id=198%3A480)

### Anatomy
**Layout with the horizontal grid**

We define a horizontal grid for content and UI elements to align to, creating a visual structure with content. We prefer this over relying heavily on boxes and lines around content as it reduces the amount of elements a user needs to scan in order to digest what they see. We believe that the user's content should be the main focus of a page, so we reduce all unnecessary distractions.

![Image showing the layout of the horizontal grid with signposts pointing to the placement of content and UI elements](https://images.ctfassets.net/8j5aqoy0ts8s/6z6Q9e8DLoZjvjqCV8rrDQ/7465c2a940fd3f67e480d9d2826bb038/grid-cols-anatomy.png)

* Global navigation: Minimum width of 60px.
* Container navigation: Minimum width of 240px.
* Content: Adaptive width
* Gutter: Fixed spacing between columns.
* Column: Guides what the content aligns to.

### Usage
In our grid system we reserve space for the navigation on the left, and apply a center-aligned 12-column adaptive layout to the content. You can apply a fixed width or a fluid grid layout. The fixed-width layout has a max-width of 960px and is useful for long form content. The fluid layout full-screen works better for screens that are data or interaction heavy.

You can combine multiple blocks of fixed and fluid layout underneath each other on a single screen. This is useful when you want to combine a piece of long form text with a code block that would be the full width of the screen.

Both layouts are adaptive. This means column widths will react to whether the navigation is expanded or not, and columns will scale according to available screen real estate. When screen drops below the max-width of the fixed layout, both grid types effectively look the same.

**Gutter Spacing**

The gutters in between columns have a fixed width and only scale when the text size scales to maintain a distinct and legible separation of content. There are three different gutter sizes to allow for different types of content spacing: compact, cozy, and comfortable.

![Gutter Spacing Image](https://images.ctfassets.net/8j5aqoy0ts8s/6RXRW2aGPHseNoV5846eEW/f89a3dc96e183f47e4e5c338c8e1ad59/grid-cols-spacing.png)

* Compact: Least whitespace between columns.
* Cozy: (Default) normal whitespace between columns.
* Comfortable: Most whitespace between columns.

**Column Layout and text**

Layouts in our products are generally in an eight or 12 column configuration. The simplest layout is a centered, single block that spans eight columns. Alternatively, the layout can be extended to use the remaining four columns if there is a need for primary and secondary information.

Using the default font size value in the type stack, we can optimize the max width of paragraphs for a comfortable reading experience. There's an overall maximum width set in the layout to ensure that the line length of text does not exceed a readable measure of 100 characters per line. At 14px, the recommended line length falls at eight columns. With the exception of code, text blocks should not be set across more than that.

![Column layouts and text](https://images.ctfassets.net/8j5aqoy0ts8s/1nSrQ0AqcydTn6b9EFILbo/dd3fb27fdf6beaafcbfd45a5e65bab78/grid-text-layout.png)

**Best Practices**

* Keep layouts simple. Consider a single block of eight columns or two blocks of eight and four for basic layout.
* Maximum line length should span up to eight columns, which is the ideal size for all content types. Do not go over this size for normal text.

**Server**

In place of the grid, use AUI's <a href="https://docs.atlassian.com/aui/latest/docs/page.html">page layout guidelines</a>.

***
# Headings (H1-H6) - _Preview_

### 4A - Augment
Exiting Headings were imported into the DECD Extended Figma library, then augmented with missing line heights, and red ruler underline. 

### Anatomy
Full list can be found in the [DECD Design System Extended Figma Library](https://www.figma.com/file/YFz6bzcX1DSAQfu4BSfm6G/Design-System-Extended?node-id=2%3A206)

Heading 1 is the only heading to contain a red ruler underline. 
![H1 Anatomy](https://github.com/DTS-STN/DECD-Design-System/blob/master/src/assets/wiki_images/H1%20Anatomy.PNG)

### Usage 
Start by checking out the general pattern and style guidance on "how and when to use page titles and headings" from the [Canada.ca Content Style Guide](https://www.canada.ca/en/treasury-board-secretariat/services/government-communications/canada-content-style-guide.html#wp5-1). 

Heading fonts must be consistent across Canada.ca pages, follow the heading hierarchy (**ADD LINK TO ACCESSIBILITY GUIDELINES**), and should be easily readable across devices. There can only be one Heading 1 per page.

There are two type sets: one for desktop and tablet and one for small devices. 

**Desktop and tablet**

When designing for desktop and tablet use the type sizing and line height below.  

![H1, H2](https://github.com/DTS-STN/DECD-Design-System/blob/master/src/assets/wiki_images/H1%2C%20H2.PNG)
![H3, H4](https://github.com/DTS-STN/DECD-Design-System/blob/master/src/assets/wiki_images/H3%2C%20H4.PNG)
![H5, H6](https://github.com/DTS-STN/DECD-Design-System/blob/master/src/assets/wiki_images/H5%2C%20H6.PNG)

**Small devices**
When designing for small devices use the type sizing and line height below. 

![Small Device H1 H2 ](https://github.com/DTS-STN/DECD-Design-System/blob/master/src/assets/wiki_images/Small%20device-%20H1%2C%20H2%20updated.PNG)
![Small device H3 H4](https://github.com/DTS-STN/DECD-Design-System/blob/master/src/assets/wiki_images/Small%20device-%20H3%2CH4.PNG)
![Small device H4 H5](https://github.com/DTS-STN/DECD-Design-System/blob/master/src/assets/wiki_images/Small%20device-%20H5%2CH6.PNG)

# Body Text (p) - _Preview_

### 4A - Accept
Body text was accepted from the [GC Design Figma Library](https://www.figma.com/file/TodbPq5LF1G6l1E3Kx2qPP/GC-Design-Library?node-id=22%3A77)

### Anatomy
![Body Text](https://github.com/DTS-STN/DECD-Design-System/blob/master/src/assets/wiki_images/Body.PNG)

### Usage

***
# Image (IMG) - _Draft_

### 4A 

### Anatomy

### Usage

***
# Section (DIV) - _Draft_

### 4A 

### Anatomy

### Usage

***
# Dividers - _Draft_

### 4A - Add
Added dividers, as they did not exist in the GC Design Library. Component can be found in the [DECD Design System Extended Figma Library](https://www.figma.com/file/YFz6bzcX1DSAQfu4BSfm6G/Design-System-Extended?node-id=380%3A269). 

### Anatomy 
* Dividers come in three states:  regular, prominent, and muted.
* The divider can be orientated horizontally or vertically. 

![Horizontal dividers regular, prominent, muted states](https://github.com/DTS-STN/DECD-Design-System/blob/master/src/assets/wiki_images/Horizontal%20dividers.PNG)

![Vertical divider states](https://github.com/DTS-STN/DECD-Design-System/blob/master/src/assets/wiki_images/Vertical%20dividers.PNG)

### Usage
Dividers are used to divide content when using whitespace isn't enough. 

Dividers can be used to separate content in a: 
* card
* table 
* content area

Do not use a divider to: 
* create a border around content or an object 
* group content together

### Examples

![Horizontal divider example](https://github.com/DTS-STN/DECD-Design-System/blob/master/src/assets/wiki_images/Horizontal%20divider%20example.PNG)
![Vertical divider examples](https://github.com/DTS-STN/DECD-Design-System/blob/master/src/assets/wiki_images/Vertical%20divider%20sample.PNG)

***
# Text Link - _Draft_

### 4A 

### Anatomy

### Usage

***
# Buttons - _Draft_

### 4A 

### Anatomy

### Usage

# Images <IMG> - _Draft_

### 4A- Augmented

The current <IMG> implementation for canada.ca was imported into the DECD Extended Figma library and additional shapes and guidance were added. 

### Anatomy

Square, rounded, thumbnail

### Usage

**Shape**
* Do not mix shapes. 
* Use shapes consistently across a product.

**Size**

Use the grids below to help size images for desktop and mobile. 

![Desktop sizing grid](https://github.com/DTS-STN/DECD-Design-System/blob/master/src/assets/wiki_images/IMG%20Sizing%20Desktop%20Grid.PNG)

**Loading**

Choose an image loading technique based on the goal and location of the image. 

* Lazy-load images: best for non-essential images. 
* Load progressive images: best for images when content relies on the related image. 
* Preload images: only if lazy loading and progressive loading is not an option. 

**Source**
 
Image content can be stored locally or linked. See [Images](https://github.com/DTS-STN/DECD-Design-System/wiki/2---Styles#images---current) and [Illustrations ](https://github.com/DTS-STN/DECD-Design-System/wiki/2---Styles#illustrations---current) for libraries and best practices. 

**Responsive** 

Ensure all image components include the responsive tag.  

**Alt text**

Always include alt text for inclusivity and accessibility purposes. See Images for best practices around writing alt text.  
