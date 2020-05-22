# Creating a new post

There are two methods to creating a new event:
1. Using Netlify CMS (graphical, UI based)
    - Pros:
        - Doesn't require hugo to be installed on your computer
        - Less tedious compared to command line
        - Slower than command line
    - Cons:
        - Can't preview changes locally, need to use deploy previews before pushing to production
        - Not as much control as using commandline (ex. can't make a new post and new event in same PR)
2. Using `hugo new` (commandline)
    - Pros:
        - Can preview changes locally
        - More control compared to UI
        - Faster
    - Cons:
        - Can be tedious
        - Requires hugo to be installed on your computer

## Using Netlify CMS
Go to `https://www.compeclub.com/admin`. You should see a login page like this:

![netlify_cms_login](https://user-images.githubusercontent.com/15524738/82685329-42f5bf00-9c11-11ea-840d-1d6e5dfebe4f.png)

Afterwards, you must authorize the CompE Club website to access your GitHub account. This will let the UI make pull requests to our repo on your behalf. Note that you must have contributor access to this repository.

![netlify_cms_authorize](https://user-images.githubusercontent.com/15524738/82685445-720c3080-9c11-11ea-9462-9903d01ff641.png)

Now, you should click `Post` on the sidebar to the right to get to the events list. You should see the events list. Make sure to sort by `Updated Date` (Descending) in order to have newer results show up at the top.

![netlify_cms_posts_page](https://user-images.githubusercontent.com/15524738/82688417-1a23f880-9c16-11ea-8e0d-034495fb7c64.png)

Now click the `New Post` button at the top. In this page, you'll see in the boxes on the right where you can change variables such as the title of the post and the date of the post. Typically, we leave use the default title for newsletter posts and only deviate the default occasionally. These variables correspond to the front matter variables in Hugo. On the bottom right, there is a body section where you can add the text of the post. Once you're satisfied, click the `Save` at the top. This will create a draft of the post that you can review before you push.

![netlify_cms_new_post](https://user-images.githubusercontent.com/15524738/82688692-87378e00-9c16-11ea-8803-73d7b6085e80.png)

Go back to the main page and click the `Workflow` button on the navbar. You should now see your new draft post in the `Drafts` queue. Note that we don't use the `In Review` or `Ready` columns.

![netlify_cms_post_editor_workflow](https://user-images.githubusercontent.com/15524738/82688868-d7aeeb80-9c16-11ea-96a5-c26d1778b350.png)

In addition, a new pull request is automatically created in this repo once you've saved the draft.

![netlify_cms_posts_pull_request](https://user-images.githubusercontent.com/15524738/82689350-8eab6700-9c17-11ea-81e9-5f9017350419.png)

Now, if you go back to the `Workflow` page in Netlify CMS and then click on your draft you should see a page to edit the draft. Click on the `View Preview` button at the top to see a preview of your changes that is created on our build server. If the button says `Check Preview` instead, wait a few minutes and then refresh the page. You can also view the preview directly from the pull request page in our repo.

![netlify_cms_post_edit](https://user-images.githubusercontent.com/15524738/82689456-bac6e800-9c17-11ea-86a3-899bc677bdb1.png)

This is the preview of our new event.

![netlify_cms_post_deploy_preview](https://user-images.githubusercontent.com/15524738/82689517-d4682f80-9c17-11ea-855d-ac50dc599e34.png)
After you are satisifed, click `Publish` on the top of the draft page for the event. Now you're done and the changes will be merged to our repo and then pushed to our build server.

![netlify_cms_post_edit](https://user-images.githubusercontent.com/15524738/82689456-bac6e800-9c17-11ea-86a3-899bc677bdb1.png)

# Using `hugo new` (commandline)

We store newsletter posts with the following path: _content/newsletter/posts/YYYY-MM-DD-compeclub-weekly.md_. 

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
date = {{ .Date }}

[sidebar]
  align = "right"
+++
SUMMARY
<br/>

### Highlights:
* Highlight 1
* Highlight 2
* Highlight 3
<br/>

### 1)  ITEM 1
<!--
Note, not all of these fields (who, what, etc.) are necessary.
Remove unnecessary fields. Remove this comment as well.
-->
**WHO:** INSERT TEXT HERE
**WHEN:**  INSERT TEXT HERE
**WHERE:** INSERT TEXT HERE
**WHAT:** INSERT TEXT HERE
<br/>

### 2)  ITEM 2
<!--
Note, not all of these fields (who, what, etc.) are necessary.
Remove unnecessary fields. Remove this comment as well.
-->
**WHO:** INSERT TEXT HERE
**WHEN:**  INSERT TEXT HERE
**WHERE:** INSERT TEXT HERE
**WHAT:** INSERT TEXT HERE
<br/>

### 3)  ITEM 1
<!--
Note, not all of these fields (who, what, etc.) are necessary.
Remove unnecessary fields. Remove this comment as well.
-->
**WHO:** INSERT TEXT HERE
**WHEN:**  INSERT TEXT HERE
**WHERE:** INSERT TEXT HERE
**WHAT:** INSERT TEXT HERE
<br/>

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