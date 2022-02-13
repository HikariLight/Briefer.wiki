## Basic idea

To extract the necessary information from a web page, we use the APIs provided by chrome, which include : 
* extraction of the web page consulted by the user
* script execution within this web page
* automatic language detection

## How it works

![Diagram reader](https://i.imgur.com/wZEchDQ.png)

### Step 1 : Get current tab

We use the `chrome.tabs.query()` API to extract the active tab that the user wants to process. 

### Step 2 : Get HTML code

We use the `chrome.scripting.executeScript()` API to execute the HTML code retrieval function. 

### Step 3 : Store information

We create a dictionary to store all information related to the web page consulted by the user (title, url, icon, HTML code, modification date, creation date, language).

