To contribute to a story, you will first have to create one, then add it to the project. 

Here are a series of steps to creating a story:
- Take the data [here](https://raw.githubusercontent.com/DSSD-Madison/Nagoya/main/data/GeoDS4Bolivia.geojson) and explore! Or, if you have a direction already:
- Consider applicable topic or tags for the story - What is your focus for your story?
- Consider relevant features in the dataset

We recommend to explore the dataset in [Deepnote](http://deepnote.com/) or porting your local changes to Deepnote - this will allow you to embed your code blocks on your site directly!

Once you have your story ready to contribute to the project:
- Go to the home page of the project: [https://github.com/DSSD-Madison/Nagoya](https://github.com/DSSD-Madison/Nagoya)
- Navigate to the topic you want to modify, and under its story folder, select "Create New File". Call the new file `[FirstName]-[LastName]-story[#].md` Use the template found below to create a story.
- For some tips on modifying a Markdown file, check out this link:
- Once you are done with your modifications, choose "Create a New Pull Request". This will create a Pull Request in the project for you
- Finally, look at the Deploy Preview and check out your story! If there are any changes you want to make, feel free to add new changes to your Pull Request
- Once you feel that it's ready, tag one of the maintainers of the project - we'll let you know once the changes are good

Here is a template to use when creating a story:

```md
---
title: My Story
author: First Last

---

This is my markdowncontent.

I can embed deepnote links here.

{{ <deepnote> }}

{{ <\deepnote> }}

I can also write pure html.

{{ <wrapper> }}
<div>
</div>
{{ <\wrapper> }}

```

