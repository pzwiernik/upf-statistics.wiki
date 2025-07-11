This website was created with [Hugo Blox](https://hugoblox.com/). More specifically, I used the [Research Group template](https://hugoblox.com/templates/details/research-group/). 

All content of the website is in the folder /content/. The most important content is:
- People in /content/authors
- Publications in /content/publication
- News in /content/post

If you want to add a new user, add the corresponding folder in /content/authors with an image avatar.jpg. Similar to add a new news item, etc. 

Alternatively, I use Netlify Identity to get a more convenient way to add new content to the page. 
When working locally, I like to work with Obsidian with 'Hugo Preview' plugin installed. RStudio is another option.

The website uses some scripts that ale located in /scripts
- update_publications.py takes the most 3 arXiv preprints for each of the predefined authors (the PIs for now)

