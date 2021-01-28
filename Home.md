Welcome to the ColorBlock wiki!
\
It was a fun and good learning experience while I built the Color Block!\
![](https://github.com/ManeeshaKondisetty/ColorBlock/blob/main/WikiDocs/Colorblock.png)
It seems simple yet tricky!\

Positioning the entire grid in the center of the screen is where the learning begins.\
I have used flex property and viewport in order to align the grid to the center of the screen.
`.master{`\
    `/* setting position of the entire grid*/`\
    `position: relative;`\
    `width: 260px;`\
    `height: 260px;`\
    `margin: 0 auto;`\
    `top: 25vh;`\
    `display: flex;`\
    `justify-content: center;`\
    `align-content: center;`\


    `flex-wrap: wrap;`\
`}`\

I have used div and span elements to build the grid and color each block differently.\

`.grid-item1 {`\
    `background-color: blue;`\
    `border: 4px;`\
    `margin-top: 5px;`\
    `margin-left: 5px;`\
    `width: 70px;`\
    `height: 70px;`\
`}`\

Each element of the grid has specific width and height in order to form the cube.
HTML:[Source code](https://github.com/ManeeshaKondisetty/ColorBlock/blob/main/ColorBlock.html)

CSS: [Source code](https://github.com/ManeeshaKondisetty/ColorBlock/blob/main/color.css)