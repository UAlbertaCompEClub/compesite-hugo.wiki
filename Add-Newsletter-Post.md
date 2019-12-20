# Creating a new post

By convention we store newsletter posts with the following path: _content/newsletter/posts/YYYY-MM-DD-compeclub-weekly.md_. 

To create a newsletter post, run the following command from the root of the repo:

`hugo new --kind newsletter content/newsletter/posts/YYYY-MM-DD-compeclub-weekly.md`

Make sure to replace YYYY with the year, MM with the month, and DD with the day.

For example, say we want to create a new post on November 8, 2019. Run:

`hugo new --kind newsletter content/newsletter/posts/2019-11-08-compeclub-weekly.md`

A new file _content/newsletter/posts/2019-11-08-compeclub-weekly.md_ will be created and populated with sample content. Replace the sample content with the contents of the newsletter for the week. 

```markdown
+++
fragment = "content"
weight = 100
categories = []

title = "CompE Club Weekly"
title_align = "left"
read_more = true 

display_date = true
date = 2019-11-07T23:23:31-07:00

summary = """
SUMMARY
"""

[sidebar]
  align = "right"
+++
SUMMARY
</br>
</br>    

### Highlights:
* Highlight 1
* Highlight 2
* Highlight 3
</br>
</br>

# 1)  ITEM 1
<!-- 
Note, not all of these fields (who, what, etc.) are necessary. 
Remove unnecessary fields. Remove this comment as well.
-->
**WHO:** INSERT TEXT HERE \
**WHEN:**  INSERT TEXT HERE \
**WHERE:** INSERT TEXT HERE \
**WHAT:** INSERT TEXT HERE
</br>
</br>

# 2)  ITEM 2
<!-- 
Note, not all of these fields (who, what, etc.) are necessary. 
Remove unnecessary fields. Remove this comment as well.
-->
**WHO:** INSERT TEXT HERE \
**WHEN:**  INSERT TEXT HERE \
**WHERE:** INSERT TEXT HERE \
**WHAT:** INSERT TEXT HERE
</br>
</br>

# 3)  ITEM 1
<!-- 
Note, not all of these fields (who, what, etc.) are necessary. 
Remove unnecessary fields. Remove this comment as well.
-->
**WHO:** INSERT TEXT HERE \
**WHEN:**  INSERT TEXT HERE \
**WHERE:** INSERT TEXT HERE \
**WHAT:** INSERT TEXT HERE
</br>
</br>

### Signing Off...
Thanks for reading this week's edition of the CompE Club Newsletter.  If you have any news or an event you want featured in future editions, contact us at <internal@compeclub.com>!  Be sure to stop by the CompE Club Room to grab a snack and say hi! Prices for most snacks have been slashed, so now is the time to buy. <33 
```

The newsletter [archetype](https://gohugo.io/content-management/archetypes/) is located at _archetypes/newsletter.md_. Although it is entirely possible to create a new newsletter post by creating a new markdown file with the correct front matter in the appropriate directory, it is recommended to use _hugo new --kind newsletter content/newsletter/posts/YYYY-MM-DD-compeclub-weekly.md_ to save time and prevent mistakes. 

# Linking event in a newsletter post
When announcing an event (ex. CompE Week) in the newsletter, it can be useful to link the page for the event from our website. To do so, you can add something like this to the newsletter post markdown:

`[Event Page]({{< ref "events/events/2020-01-06-compe-week-resume-workshop.md" >}})`

[Hugo documentation on links and cross references](https://gohugo.io/content-management/cross-references/).

# Further Reading
https://learn.netlify.com/en/cont/archetypes/