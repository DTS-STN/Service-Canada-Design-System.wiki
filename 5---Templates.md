# Generic Screen/Page



# HTTP Error Pages

## 4A - Alter
We altered 4 main existing error pages in the [Extended GC Design Library - DECD](https://www.figma.com/file/YFz6bzcX1DSAQfu4BSfm6G/Design-System-Extended?node-id=1126%3A215), by creating versions for both the authenticated and non-authenticated spaces, using the proposed Service Canada headers. We also changed the text under 'What next' to link to either the Service Canada homepage (non-authenticated space) or the My Service Canada Account dashboard (authenticated space). 


## Usage
There are 4 error page types as follows:
* Error 401 - Not found
* Error 410 - Gone (Use the same template as Error 401 page, just change the error code label on the page to 410)
* Error 500 - Internal server error
* Error 503 - Service unavailable 

For more information about these errors, please visit [this link about error codes.](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status)


## Details
The [DECD Design System Extended Figma Library](https://www.figma.com/file/YFz6bzcX1DSAQfu4BSfm6G/Design-System-Extended?node-id=1126%3A215)contains error page templates for each of these error types in French, English, Bilingual, and for desktop and mobile, and for the authenticated and non-authenticated spaces. The bilingual error pages are used when the website cannot determine the user's language preferences, and so the header and footer are removed from these pages. 