# Documentation
When documenting articles, the following sections should be included:

1. **4A Assessment** - Provide an overview of what exists in the Canada.ca Design System and Core GC Design Library, and what the DECD Design System proposes to accept, alter, augment, or add.
2. **Details** - When accepting, provide links to the resources and brief description of the contents. When altering, augmenting, or adding, provide a visual example via screenshot (if possible)

***
# Browser Support

## Supported Browser
Supported browsers are the latest browser versions that are tested against Design System.

 <table>
  <tr>
    <th>Browser</th>
    <th>Supported versions</th>
  </tr>
  <tr>
    <td>Chrome</td>
    <td>latest</td>
  </tr>
  <tr>
    <td>Firefox</td>
    <td>latest and extended support release (ESR)</td>
  </tr>
  <tr>
    <td>Edge</td>
    <td>2 most recent major versions</td>
  </tr>
  <tr>
    <td>Safari</td>
    <td>2 most recent major versions</td>
  </tr>
</table>

## Non-supported Browser
Design System does not support any version of IE, including IE 11. Tailwind CSS is design and tested for the latest stable versions of Chrome, Firefox, Safari and Edge. There is no support for Internet Explorer browsers including IE 11. More information regarding supported browsers regarding Tailwind can be found at https://tailwindcss.com/docs/browser-support.

***
# Device Support - _Current_

### 4A - Augment

While Canada.ca does not define specific devices to be supported, but has general guidance in terms mobile usage under their [Standard on Optimizing Websites and Applications for Mobile Devices](https://www.tbs-sct.gc.ca/pol/doc-eng.aspx?id=27088#appD). The following guidance is provided for DECD use.

In Appendix B: Project requirements, it states that:
>  Managers, functional specialists, and equivalents are responsible for ensuring the following for device-based mobile application projects: Support at a maximum the mobile operating systems that have at least 5 per cent of either the world or Canadian mobile market share

A quick Google search reveals the following statistical ranges in **Canada** as of December 2021 (via gs.statcounter.com):
* Device: Desktop (55-59%); Mobile (35-40%); Tablet (4.85-5.69%)
* Resolution: 1920x1080 (20-23%); 1366x768 (18-21%); 1536x864 (9-10%); 1440x900 (6-7%); 1280x720 (5.1-5.8%)
* Vendor: Apple (52-55%); Samsung (27-29%); Huawei (7-9%)
* Browser: Chrome (63-65%); Safari (18-20%); 

Additionally, Canada.ca provides [guidance on how to design for web and mobile](https://www.canada.ca/en/treasury-board-secretariat/services/government-communications/federal-identity-program/technical-specifications/web-mobile-presence.html).

In the Introduction, they state: 
> This document is a companion to the [Standard on Web Usability](http://www.tbs-sct.gc.ca/pol/doc-eng.aspx?id=24227) and to the [Standard on Optimizing Websites and Applications for Mobile Devices](http://www.tbs-sct.gc.ca/pol/doc-eng.aspx?id=27088). It describes how to optimize websites and Web applications for mobile devices, as well as the layout and design specifications for websites, Web applications and device-based mobile applications. This ensures that Government of Canada websites, Web applications and device-based mobile applications are recognizable, easy to use and optimized for a wide variety of devices, such as smart phones (small device screens), tablets (medium device screens) and desktop computers (large device screens).

**Terms used in this document**:
* Device screen refers to the physical screen of a device used to view a page/screen.
* Page/screen refers to the entire canvas upon which the elements of the site/application are laid out.
* Viewport refers to the window through which the page/screen is viewed.

**How to use this document**:

If designing a website or a Web application, implement all of the following specifications:
* Optimizing websites and Web applications for mobile devices.
* Layout and design specifications for small device screens.
* Layout and design specifications for medium device screens.
* Layout and design specifications for large device screens.
* Layout and design specifications for print.
* Design specifications for archived content.

If designing a device-based mobile application, implement all of the following specifications:
* One or more of the following screen specifications:
* Layout and design specifications for small device screens.
* Layout and design specifications for medium device screens.
* Design specifications for application icons for device-based mobile applications.
* Design specifications for application launch screens for device-based mobile applications.
* Design specifications for the launch sequence of device-based mobile applications.

For more details, see the [Technical specifications for the Web and mobile presence](https://www.canada.ca/en/treasury-board-secretariat/services/government-communications/federal-identity-program/technical-specifications/web-mobile-presence.html)
***
# Governing Standards

### [Government of Canada Digital Standards ](canada-ca.github.io/digital-playbook-guide-numerique/views-vues/single-page-seule/en/digital-standards.html#work-in-the-open-by-default )

🔗 https://canada-ca.github.io/digital-playbook-guide-numerique/views-vues/single-page-seule/en/digital-standards.html#work-in-the-open-by-default

Includes guidelines, checklists, and implementation guides to enable teams to: 
* share evidence, research, and decision making openly, and
* make sensitive data, information, and newly developed code open for sharing and reusability.


### [Standard on Web Usability ](https://www.tbs-sct.gc.ca/pol/doc-eng.aspx?id=24227) 

🔗 https://www.tbs-sct.gc.ca/pol/doc-eng.aspx?id=24227

Describes the usability requirements for Government of Canada websites, including requirements for domain names, terms, conditions and archiving online web content, as well as common page layouts and visual design elements.

### [Standard on Web Accessibility- Canada.ca ](https://www.tbs-sct.gc.ca/pol/doc-eng.aspx?id=23601)
🔗  https://www.tbs-sct.gc.ca/pol/doc-eng.aspx?id=23601

Ensures the uniform application of a high level of web accessibility across Government of Canada websites and web applications.

### WCAG 2.0 

(list does not include AAA standards, only A and AA)

**[WCAG 2.0 Guidelines](https://www.w3.org/TR/WCAG20/#guidelines)**

🔗 https://www.w3.org/TR/WCAG20/#perceivable 

A wide range of recommendations for making Web content more accessible to a wider range of people with disabilities, including blindness and low vision, deafness and hearing loss, learning disabilities, cognitive limitations, limited movement, speech disabilities, photosensitivity and combinations of these. Following these guidelines will also often make your Web content more usable to users in general. 

**[WCAG 2.0 and WCAG 2.1: Bringing Accessibility into the 21st Century](https://go.3playmedia.com/hubfs/WP%20PDFs/WCAG%20wp%20final-1.pdf)**

🔗 https://go.3playmedia.com/hubfs/WP%20PDFs/WCAG%20wp%20final-1.pdf  

An overview of:
*  WCAG 2.0, which uses four design principles (each with their own guidelines and corresponding success criteria of level A, AA, or AAA), and
*  WCAG 2.1, which is backwards compatible with WCAG 2.0 (the 2.0 success criteria are the same as in 2.1, but 2.1 has additional guidelines).

### [Policy on Communications and Federal Identity](https://www.tbs-sct.gc.ca/pol/doc-eng.aspx?id=30683)

🔗 https://www.tbs-sct.gc.ca/pol/doc-eng.aspx?id=30683

Gives context and rules for how the Government of Canada (GC) enables communication with the public about policies, programs, services and initiatives, including the administration of the GC official symbols.

### [Directive on the Management of Communications](https://www.tbs-sct.gc.ca/pol/doc-eng.aspx?id=30682)

🔗 https://www.tbs-sct.gc.ca/pol/doc-eng.aspx?id=30682

Provides rules for managing and coordinating communications, including procedures for advertising, public opinion research, social media and web communications.

### [Standard on Web Interoperability](https://www.tbs-sct.gc.ca/pol/doc-eng.aspx?id=25875)

🔗 https://www.tbs-sct.gc.ca/pol/doc-eng.aspx?id=25875 

Improves Canadians’ web experience by using technologies that support mobile devices and by making information technology easier to use in order to find government information.

### [Standard on Optimizing Websites and Applications for Mobile Devices ](https://www.tbs-sct.gc.ca/pol/doc-eng.aspx?id=27088)

🔗 https://www.tbs-sct.gc.ca/pol/doc-eng.aspx?id=27088

Sets out requirements for ensuring the optimization of Government of Canada websites and applications with respect to mobile devices, and permits only the justifiable use of device-based mobile applications.

### [Guidance on Publishing in the Government of Canada ](https://www.canada.ca/en/treasury-board-secretariat/services/government-communications/guidance-publishing-government.html)

🔗 https://www.canada.ca/en/treasury-board-secretariat/services/government-communications/guidance-publishing-government.html 

This guidance supports the requirements in the Policy on Communications and Federal Identity, Directive on the Management of Communications and Procedures for Publishing.

### [Procedures for Publishing ](https://www.tbs-sct.gc.ca/pol/doc-eng.aspx?id=27167)

🔗 https://www.tbs-sct.gc.ca/pol/doc-eng.aspx?id=27167

Outlines procedures to ensure the ready availability and efficient, cost-effective publication of your communications products.

### [Official Languages Act ](https://laws-lois.justice.gc.ca/eng/acts/O-3.01/)

🔗 https://laws-lois.justice.gc.ca/eng/acts/O-3.01/

An Act respecting the status and use of the official languages of Canada.

### [Canada.ca Content Style Guide ](https://www.canada.ca/en/treasury-board-secretariat/services/government-communications/canada-content-style-guide.html#toc1)

🔗 https://www.canada.ca/en/treasury-board-secretariat/services/government-communications/canada-content-style-guide.html#toc1

This guide establishes the rules you must use to develop and edit English web content that will be published on a Government of Canada website. 

# What's New
# Providing Feedback
# Using the Design System
# About the Design System