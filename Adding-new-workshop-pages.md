# How to add a new workshop page the website

Thanks for agreeing to help us add to this website!! Here are a couple of step by step instructions for things you might want to do!

1. Write up you workshop page in MarkDown [Following these guidelines](#markdown-workshop-pages)
2. or..you use your favorite html writing tool to write you workshop page content in html
3. [Link your new workshop page to the website]


## Markdown Workshop Pages
Most of our workshop pages are written in Markdown (like this wiki). Following the template structure shown below.
It's fairly easiest way to to create your file directly in the github website interface. Going to the **workshops** folder and then clicking on the **Create New File** Button to the top right. Remember to use the file extension ".md"

**Tip**:You can checkout any other workshop pages in **raw** view to get some ideas.

### Markdown Template
```







```

## Link your new workshop page to the website

To link your new workshop page to the front page of the website. Do to the **_posts/** and edit the **details.md** file.

**Note:** add the link to your .md file **without the extension

For example: the link to the "spreadsheets.md" workshop page is printed below
```
<a href="#workshop-schedule-and-registration">Register</a> | <a href="{{site.root}}/workshops/spreadsheets">Webpage</a>
```
Also, once you add the link. It might take up to an hour for the page content to update.