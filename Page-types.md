Now there are 3 page types: CONSOLE, PAGE and MIXED. This types are used by content script to create DOM tree. CONSOLE and PAGE pages are connected on the background script level and have a message tunnel between.

### CONSOLE
Console page, consists of one Console block.

### PAGE
Page which contains iframe with url given by user and tracking by CONSOLE page

### SEPARATOR
Consist of Page, Separator and Console blocks.