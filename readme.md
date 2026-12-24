# Home of https://demo.brimstone.it

Edit the web pages within the src directory - the action will automatically deploy to the demo.brimstone.it static Web App in Azure. 

Click on Actions above to check the progress.

There is also a DNS zone in Azure for brimstone.it - registrant is still livetodot.net, however the nameservers point to Azure therefore all DNS records now held in Azure including A, CNAME and MX records. 

This site is written using the Astro platform (https://astro.build/) - instructions below:

## Making Changes to the Site

In the demo branch, the following pages can be changed to update the sections on the home page:

* src/pages/index.astro - main page
* src/data/services.astro - the services you offer
* src/data/testimonials.astro - testimonials you've received
* src/data/projects.astro - projects you've worked on
* src/data/cv.json - that's where you edit your experience, skills and education text later.

