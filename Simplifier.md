## Basic idea

The main ideal of this part is to make the web page selected by the user more easily readable. This is done by removing non-essential content like header, navigation bar, ads, footer. 

## How it works 

The entire process on the HTML code is performed on the DOM tree. 

![Diagram]()

### Step 1 : Pre-Processing

We start by browsing the DOM tree by deleting the tags and the unwanted class name / id :

`const unwantedTags = ['table', 'noscript', 'head', 'script', 'style', 'symbol', 'path', 'footer', 'nav', 'iframe', 'link'];`

`const unwantedAttributes = ['edit', 'pane-custom', 'josh', 'connatix', 'read-more', 'related', 'see_also', 'note', 'metadata', 'indicator', 'source', 'ref', 'nowrap', 'navigation', 'search', 'reference', 'click', 'toc', 'atm', 'banner', 'breadcrumbs', 'btn', 'button', 'card', 'comment', 'community', 'cookie', 'copyright', 'extension', 'extra', 'footer', 'footnote', 'hidden', 'langs', 'menu', 'nav', 'notification', 'popup', 'replies', 'rss', 'inline', 'sidebar', 'share', 'social', 'sponsor', 'supplemental', 'widget'];`

To then restructure the paragraphs and title : 

![paragraph restructuration](https://i.imgur.com/3oFbl12.png)

### Step 2 : Processing

We remove some specific HTML tag (`head`, `header`, `footer`) that we are sure we don't need : 

`/<\s*(head|header|footer)[^>]*>((.|\n)*?)<\s*\/\s*(head|header|footer)[^>]*>/g`

### Step 3 : Extract important contents

We extract the HTML tags we want to use for the rest of the process : 

`/(<\\s*(p(?![a-z])|h[0-9]+)[^>]*>((.|\n)*?)<\\s*\\/\\s*(p(?![a-z])|h[0-9]+)[^>]*>)|<\\s*img[^>]*>/g`

### Step 4 : Removing attributes

The objective of this part is to remove all the attributes of the HTML tags, except the attributes `src` and `alt` which will be useful for the images : 

`/([a-z]+)\\s*=\\s*("|\')[^("|\')]*\\n*("|\')/g`

The replace function, allows to use a callback function to perform a particular action depending on the selected attribute. 

### Step 5 : Removing tag inside tag

The idea behind this step is to remove any tag that is a child of another tag in order to facilitate the processing of the HTML code. The tags concerned are mainly `<strong>`, `<i>`, `<b>`, or `<a>`. 

To do this we detect the opening of two tags without any of them being closed, and then delete them : 

`/<\s*[^>]*\s*>((.|\n)*?)<\s*\/\s*[^>]*>/i`

### Step 6 : Create list of dictionary

At each title (involving the change of part) a new dictionary is created under the form : `'tag' : 'content'`.