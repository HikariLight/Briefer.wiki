## Basic idea

To extract the necessary information from a web page, we use the APIs provided by chrome, which include : 
* extraction of the web page consulted by the user
* script execution within this web page
* automatic language detection

## How it works

![Diagram reader](https://imgur.com/a/BtvR6KD)

### Step 1 : get current tab

We use the `chrome.tabs.query()` API to extract the active tab that the user wants to process. 

### Step 2 : get html code

We use the `chrome.scripting.executeScript()` API to execute the html code retrieval function. 

### Step 3 : store informations

We create a dictionnary to store all information related to the web page consulted by the user (title, url, icon, html code, modification date, creation date, language).

