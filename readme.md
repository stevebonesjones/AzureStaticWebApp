# Home of https://demo.brimstone.it

Edit the web pages within the src directory - the action will automatically deploy to the brimstone.it static Web App in Azure. 

Click on Actions above to check the progress.

There is also a DNS zone in Azure for brimstone.it - registrant is still livetodot.net, however the nameservers point to Azure therefore all DNS records now held in Azure including A, CNAME and MX records. 

This site is written using the Astro platform (https://astro.build/) - instructions below:

## What you need to do

In the demo branch, replace these files with the ones in the zip:

* src/pages/index.astro
* src/styles.css
* src/data/site.js

Add one new file, src/data/cv.json. That's where you edit your experience, skills and education text later.
