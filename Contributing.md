In this repo, branch protection is enabled on master (even for admins). So to contribute, you must open an merge a pull request into master.

First create a new branch:

`git checkout -b new-branch-name`

Then, add and commit your changes. Finally, push your changes to a remote branch with the same name as your local branch:

`git push -u origin HEAD`

Then, create a pull request in Github. As part of our site's build process, a version of the site with your changes gets built and deployed to a temporary url in Netlify. This is called a [Deploy Preview](https://www.netlify.com/blog/2016/07/20/introducing-deploy-previews-in-netlify/). **BEFORE YOU MERGE THE PULL REQUEST, CHECK THE DEPLOY PREVIEW ON NETLIFY**. To do this, click the details button next to the _Deploy Preview_ Github check. Check for any spelling mistakes or weird bugs on the website and fix it. You can keep iterating over one pull request as much as you need.

![netlify-deploy-preview](https://github.com/UAlbertaCompEClub/compesite-hugo/blob/master/static/images/netlify-deploy-preview.png)
