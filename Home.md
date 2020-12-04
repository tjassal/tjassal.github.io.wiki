Notes moving forward:

Retain projects page as landing page. Rename it and remove posts to keep all text on the image. Alternatively, point to current projects as blog posts - this would allow the tabs to be cleaner. These can also fall in a research page. 

Google analytics not working - got it working, see email from Mike on 8/17/20

### Lab logo
Instead of lab name, you can import an image/logo (so I can have the carriage return)

### image sizing
Can I change the size of the image scaling? I can't seem to find that and I'm at the mercy of resizing outside of gitpages.
It doesn't seem like it - but it is set up to handle a typical photo size and scale it for a banner (it really only crops the top and bottom - and zooms it in a little bit). I need to determine the optimal size/res so it doesn't look too pixelated, but won't use a ton of space when I push back up to git. 

**Solution**
Don't crop images - the theme's style is set to turn a normal photo into a banner. Image size for crisp banners is best at 1-2 mb (about a 50% pixel scaling from traditional 8 mb image). Note: I occasionally crop the bottom to force their to be more sky so page title is in sky.

### Social buttons:
Solution - download my own socials.html (rename it) and call it where I want it. Duplicate it for each person and rename it accordingly. Don't use the themes built in social buttons. 
Get academic icons and font awesome. Don't use the built in socials in the theme (I don't want them in the header anyway). Then create a separate .html file that is called for each person (e.g. socials-Tim.html). Note: Josh did his in html. I need to call an html file from md.

Alternatively, see Kara's site and try to duplicate without using socials as a header. 

**Solution: ** I was able to get the academicicons to work, but not the font awesome. So I use separate code and thumbnail pics to generate the email, twitter, github icons, then add in the academicicons. To do this for other lab members, copy the code on people.md and set the addresses. If they also have academic icons, I need to create a separate socials-Person.html page (based on socials-Tim.html). Yes, this worked for Nick's socials. 

### Lab notebook:
I can't figure out how to add text at below the last post at the bottom of the page. 

#Tab order (I can include more with the lab log):
About   Lab Notebook   Research   Publications   Teaching   Contact

### Convert html to md (from wordpress.org archive)
can batch download files at:
https://cloudconvert.com/html-to-md
+rename files to what they will be called in gitpages
+find photos and update names
+clean out all of the WP junk in each post, or paste into a clean md file

##comments
I have disqus up and running on all posts. However, it's not pulling in my old comments yet. Check back on clusterR post (there might be a lag to associate with it). 

## Sitemap
I attempted to add a dynamic sitemap thru jekyll. However, I don't think that worked, so I added a manual sitemap.xml.
I was able to get this configured with static urls for my pages and a dynamic link for my posts. 
See https://assallab.org/sitemap.xml to see all of the urls that are being crawled. 
However, when I check the Google Search Console for analytics, it says there is a general error (web search suggests my page might be blocking the googlebot). However, the date is from 9/30/20, so it could be delayed. Check back in a few weeks. **Later in the day, I checked and it worked! Site map successfully processed!**

For what it's worth, I can find an individual post on google using "assal lab venice", but I cannot find my research page using "assal lab research". This will be a good test. Or maybe it's because it's so easy to find in the search with those phrases. Hmm: "assal lab pubs" works. Keep an eye on this. 
