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
Content
- [Image](#image)
- [Paragraph](#paragraph)
- [Table](#table)
- [Deepnote](#deepnote)

Structuring
- [Columns](#columns)


### Image
Represents an image.
> Note: If you've uploaded an image to the project and are looking to reference the url, the root folder "/" is the content folder.
> The the second image will render the image at `contents/topics/sustainable-cities-and-communities/Stories/My-Images/example.png`
```
{{< image class="small/medium/large" src="url" alt="alt text" >}}
{{< image class="medium" src="/topics/sustainable-cities-and-communities/Stories/My-Images/example.png" alt="alt text" >}}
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

### Deepnote
Represents a deepnote embed.
```
{{< deepnote src="https://embed.deepnote.com/0106b077-076a-4293-bd5e-ee96c5019ca7/b0a17adb60f14867b8dd621a1f3072d5/aa4bd3c87d9b4222b0e3c03895374ef3?height=346.72918701171875" >}}
```

### Columns
Splits the content into the number of columns desired.
```
{{< columns 2 >}}
{{< deepnote src="https://embed.deepnote.com/0106b077-076a-4293-bd5e-ee96c5019ca7/b0a17adb60f14867b8dd621a1f3072d5/aa4bd3c87d9b4222b0e3c03895374ef3?height=346.72918701171875" >}}
||
{{< deepnote src="https://embed.deepnote.com/0106b077-076a-4293-bd5e-ee96c5019ca7/b0a17adb60f14867b8dd621a1f3072d5/f1278fed86fd435c84419ea9a8457eef?height=274.3645935058594" >}}
{{</ columns >}}
```