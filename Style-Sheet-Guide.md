# Style Sheet Guide

In NoteSharp you can create your own style sheets and use them when rendering the markdown of any of your notes. 

The style sheet you create is added to the front of the html between `<style>` tags. This means that you can use any valid CSS in the style sheet; plus, with internet access it's easy to use any google font that you like.

## Creating and Using Custom Styles



## Fonts

Google fonts makes it easy to use any font you like.

1. Go to [fonts.google.com](https://fonts.google.com/)

<img src="https://imgur.com/FTn9krn.jpg" width=200/>

2. Choose one or more fonts that you want, then look at the selected fonts. Choose _**embed**_ and the **_@import_** option.

<img src="https://imgur.com/flp9RYa.jpg" width=200/>

3. At the start of your style sheet, put the @import thing that was generated for your fonts (without the <style> tags). Then you can use the CSS rules that it generates wherever you like to change the font of things.

<img src="https://imgur.com/2qTLHLt.jpg" width=200/> 

The result in this example:

<img src="https://imgur.com/NpNuJ56.jpg" width=200/>


