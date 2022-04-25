The [Extended GC Design Library - DECD](https://www.figma.com/file/YFz6bzcX1DSAQfu4BSfm6G/Design-System-Extended?node-id=1126%3A215) contains error page templates for each of 401, 410, 500, and 503 error types in French, English, Bilingual, for desktop and mobile, and for the authenticated and non-authenticated spaces. The bilingual error pages are used when the website cannot determine the user's language preferences, and so the header and footer are removed from these pages. 

# Overview
## Authenticated desktop
![Error template for authenticated desktop](https://github.com/DTS-STN/DECD-Design-System/blob/main/src/assets/wiki_images/Authenticated%20desktop%20400.png)

## Authenticated mobile 
![Error Authenticated mobile](https://github.com/DTS-STN/DECD-Design-System/blob/main/src/assets/wiki_images/Authenticated%20mobile%20400.png)

## Unauthenticated desktop
![Unauthenticated 400 desktop](https://github.com/DTS-STN/DECD-Design-System/blob/main/src/assets/wiki_images/Unathenticated%20Desktop%20400.png)

## Unauthenticated mobile
![Unauthenticated 400 mobile](https://github.com/DTS-STN/DECD-Design-System/blob/main/src/assets/wiki_images/Unauthenticated%20mobile%20400.png)

The [Extended GC Design Library - DECD](https://www.figma.com/file/YFz6bzcX1DSAQfu4BSfm6G/Design-System-Extended?node-id=1126%3A215) contains all error page templates. 

# Usage

## When to use
There are 4 error page types as follows:
* Error 401 - Not found
* Error 410 - Gone (Use the same template as Error 401 page, just change the error code label on the page to 410)
* Error 500 - Internal server error
* Error 503 - Service unavailable 

For more information about these errors, please visit [this link about error codes.](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status)
# Related components 
[Form error messages](https://github.com/DTS-STN/DECD-Design-System/wiki/Forms:-Error-Messages-(in-progress))

# 4A Assessment
We altered 4 main existing error pages in the [Extended GC Design Library - DECD](https://www.figma.com/file/YFz6bzcX1DSAQfu4BSfm6G/Design-System-Extended?node-id=1126%3A215), by creating versions for both the authenticated and non-authenticated spaces, using the proposed Service Canada headers. We also changed the text under 'What next' to link to either the Service Canada homepage (non-authenticated space) or the My Service Canada Account dashboard (authenticated space). 