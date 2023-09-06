# Edit: This page is currently under revisions

Below are the steps to contributing your own story to the site!

### What is a Story?
A story is a blog post-like blurb written under a topic as an analysis for that particular topic and its relevant data features. 

Check out some of the existing stories on the site [here](https://quarcs-data.netlify.app/).

# Drafting a New Story
Here are a series of steps to creating a story:
- Take the data [here](https://raw.githubusercontent.com/DSSD-Madison/Nagoya/main/data/GeoDS4Bolivia.geojson) and explore! Or, if you have a direction already:
- Consider applicable topic or tags for the story - What is your focus for your story?
- Consider relevant features in the dataset

> We highly recommend to explore the dataset in [Deepnote](http://deepnote.com/) or porting your local changes to Deepnote - this will allow you to embed your code blocks on your site directly for your story!

# Contributing your Story
Once you have your story ready to contribute to the project, the main steps will be to:
1. Creating a Pull Request with your story
2. Adding proper tags and information to your story
3. Formatting your story to your liking
4. Looking at your story in the Deploy Preview and repeating 3 until you think it's ready for review
5. Add a reviewer and update your Pull Request!

Now, let us dive into each of the respective steps:

### 1. Creating a Pull Request with your story
- Go to the home page of the project: [https://github.com/DSSD-Madison/Nagoya](https://github.com/DSSD-Madison/Nagoya)
- Navigate to the topic you want to modify, and under its story folder, select "Create New File". Call the new file `[FirstName]-[LastName]-story[#].md`
> Confused on which topic is the one your want? On the website, the url should match the folder name for the topic you're under. You can use that to locate the correct folder 👍
- Use this template to create your story
```md
---
title: StoryTitle
author: First Last
date: 2023-03-22
data: "https://raw.githubusercontent.com/DSSD-Madison/Nagoya/main/data/GeoDS4Bolivia.geojson"
deepnote: "https://deepnote.com/workspace/nagoya-37706a5f-ac0c-475f-a705-6cb1d48afb20/project/Nagoya-0106b077-076a-4293-bd5e-ee96c5019ca7/notebook/graphing_bolivia-b0a17adb60f14867b8dd621a1f3072d5"
summary: This is a brief summary of my story
categories: ["Poverty", "Childcare"]
---

Hello, this is a markdown file for my story.

```
- Rename your branch "story/[FirstName]-[LastName]"
- Choose "Create a New Pull Request"

You should now see your blank story under the "Pull Requests" tab!

### 2. Adding proper tags and information to your story
You'll want to get back to your markdown file that you created. To do this:
- Go to the home page of the project: [https://github.com/DSSD-Madison/Nagoya](https://github.com/DSSD-Madison/Nagoya)
- Under the branches tab, switch to your branch - "story/[FirstName]-[LastName]"
- Renavigate to the spot where you added your story
- Click on the pencil option to modify your story

Now that you're editing your story, check out the top part of the file. The information in between the three dashes (`---`) is metadata for the file. You'll want to configure these so you're credited correctly for your story and that it's searchable for future use!
- Adjust the title, author, and date of the file

Now, commit your changes, and you should see the Pull Request update.

### 3. Formatting your story to your liking
Head back to step 2 and renavigate to your branch and file. You'll be able to add content below the metadata section of the file.

- For some tips on modifying a Markdown file, check out this link: https://www.markdownguide.org/getting-started/
Aside from Markdown, we've written up some Hugo shortcodes that make adding/formatting deepnote embeds, images, etc. a bit easier on your story. See the shortcodes tab for more information on the list.
> Hugo accepts both Markdown and HTML tags directly in the content, but if possible, please try to use just the Markdown and provided shortcodes for formatting.

### 4. Looking at your story in the Deploy Preview and repeating 3 until you think it's ready for review
Head over to your Pull Request. Under the comments, you shohuld see an attached bot that provides a deploy preview to see a site with your story contributed! This can help to adjust the formatting of your story if something is out of place.

> If you're looking for more customization, look into getting Hugo running locally so you can instantly reload your changes.

### 5. Add a reviewer and update your Pull Request!
On the right side of your pull request, tag one of the contributors for review - we'll do our best to respond quickly and note if there's anything to change!
