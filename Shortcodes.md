In Hugo, the content folder stores Markdown files that provide text and information, while the layouts folder provides a template to structure the content in the project. 

In addition, **shortcodes** allow you to template portions of your content as follows:

```md
{{< shortcode >}}
My shortcode content here
{{</ shortcode >}}
```

These can provide formatting for your story - columns, organization, and others. \
Also, if you're embedding links, images, or videos to your story, shortcodes could be similarly useful.

Some shortcodes also have properties, which allow you to easily customize the appearance or set up of a shortcode for your story. For example,

```md
{{< image class="small" src="https://wcs.smartdraw.com/chart/img/basic-bar-graph.png?bn=15100111862" alt="bar graph" >}}
```

Below is a list of shortcodes that we have implemented, as well as how to use them:
- [Image](#image)
- [Paragraph](#paragraph)
- [Table](#table)


### Image
Represents an image.
```
{{< image class="small/medium/large" src="url" alt="alt text" >}}
```

### Paragraph
Represents a paragraph.
```
{{< paragraph class="small/medium/large" >}}
My paragraph here
{{</ paragraph >}}
```

### Table
Represents a markdown table.
```
{{< table >}}
| **Col 11**         | **Col 2**     |
| ------------------ | ------------- |
| Data 1             | Data 2        |
{{< /table >}}
```