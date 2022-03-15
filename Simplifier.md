## Basic idea

The main ideal of this part is to make the web page selected by the user more easily readable. This is done by removing non-essential content like header, navigation bar, ads, footer. 

## How it works 

The entire process on the HTML code is performed on the DOM tree. 

### Step 1 : Pre-Processing

We start by browsing the DOM tree by deleting the tags and the unwanted class name / id :

`const unwantedTags = ['noscript', 'head', 'script', 'style', 'symbol', 'path', 'footer', 'nav', 'iframe', 'link'];`

`const unwantedAttributes = ['edit', 'pane-custom', 'josh', 'connatix', 'read-more', 'related', 'see_also', 'note', 'metadata', 'indicator', 'source', 'ref', 'nowrap', 'navigation', 'search', 'reference', 'click', 'toc', 'atm', 'banner', 'breadcrumbs', 'btn', 'button', 'card', 'comment', 'community', 'cookie', 'copyright', 'extension', 'extra', 'footer', 'footnote', 'hidden', 'langs', 'menu', 'nav', 'notification', 'popup', 'replies', 'rss', 'inline', 'sidebar', 'share', 'social', 'sponsor', 'supplemental', 'widget'];`

![pre-processing](https://i.imgur.com/UdaBtx6.png)

To then restructure the paragraphs and title : 

![paragraph restructuration](https://i.imgur.com/3oFbl12.png)

### Step 2 : Processing

#### Step 2.1 : Extract text node

We first start by extracting every node that doesn't contain children node into a list.

![extract-node](https://i.imgur.com/FQqLVbG.png)

#### Step 2.2 : Scoring node

We assign a score to each extracted node according to different parameters :

- Difference between title and paragraph
- Score commas
- Score the number of characters

![scoring-node](https://i.imgur.com/8565SKb.png)

Then we define a threshold to select important content

We also scoring images. If the image is close to an important content, it is selected.

![apply-treshold](https://i.imgur.com/BcG73l2.png)

### Step 3 : Post-processing

Post-processing is applied to the selected content to detect unexpected content. For example, titles without a paragraph (title sequence) are removed.

### Step 4 : Data formatting

The main content is formatted as a `[tag, content]` list. For each title encountered, a new list is created to divide the article into separate section.

![data-formatting](https://i.imgur.com/yYv2pbF.png)