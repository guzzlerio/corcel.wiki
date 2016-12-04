# Publishing with Hugo

This title should really read "How to automate the publishing of HUGO to render github pages" but I thought that was too snappy. 

There is a very helpful page ([https://gohugo.io/tutorials/github-pages-blog/](https://gohugo.io/tutorials/github-pages-blog/)) which shows two scripts that initialise your repo and the second which allows you to deploy there after.  One thing which the script does not show you however is how to include a CNAME so that you can have a custom url for your github pages.

TL;DW -> Checkout the repos like tutorials.corcel.io which contains init.sh and deploy.sh.  

**IMPORTANT** When starting off with a new repository ensure you do not have a `public` folder!