### Image Engine URL Parameters Manual

This document provides an overview of the query string parameters available for the Image Engine (MARLIN) URL, which are used to modify and optimize image assets. Below is a list of parameters and their descriptions:

#### Query String Parameters

All available parameters are width, height, fit, format, quality, dpr, screenWidth, filter, light, color, brightness, contrast,
            sharpness, depth, gamma, blur, rotate, flip, flop, normalize, median, aiEnhance,
            red, green, blue, highlights, shadows, maxHeight, maxWidth, onCanvas, canvasBorder, padding, bgColor, 
            canvasBlur, canvasZoom, watermarkUrl, and level

1. **width**: Specifies the width of the image.
   - **Example**: `width=500`

2. **height**: Specifies the height of the image.
   - **Example**: `height=300`

3. **fit**: Determines how the image should be resized to fit the specified dimensions.
   - **Options**: `cover`, `contain`, `fill`, `inside`, `outside`
   - **Example**: `fit=fill`

4. **format**: Specifies the image format.
   - **Options**: `jpg`, `png`, `webp`, etc.
   - **Example**: `format=jpg`

5. **quality**: Sets the quality of the image (1-100).
   - **Example**: `quality=85`

6. **screenWidth**: Adjusts the image based on screen width.
   - **Example**: `screenWidth=1080`

7. **filter**: Applies a specific filter to the image.
   - **Example**: `filter=sepia`

8. **light**: Adjusts the lightness of the image.
   - **Example**: `light=10`

9. **color**: Adjusts the color intensity.
   - **Example**: `color=20`

10. **brightness**: Changes the brightness of the image.
    - **Example**: `brightness=15`

11. **contrast**: Alters the contrast level.
    - **Example**: `contrast=10`

12. **sharpness**: Modifies the sharpness.
    - **Example**: `sharpness=5`

13. **depth**: Adjusts the depth of the image.
    - **Example**: `depth=30`

14. **gamma**: Changes the gamma value.
    - **Example**: `gamma=0.8`

15. **blur**: Applies a blur effect.
    - **Example**: `blur=5`

16. **rotate**: Rotates the image by the specified degrees.
    - **Example**: `rotate=90`

17. **flip**: Flips the image horizontally.
    - **Example**: `flip=true`

18. **flop**: Flips the image vertically.
    - **Example**: `flop=true`

19. **normalize**: Normalizes the image.
    - **Example**: `normalize=true`

20. **median**: Applies a median filter.
    - **Example**: `median=2`

21. **aiEnhance**: Enhances the image using AI.
    - **Example**: `aiEnhance=true`

22. **red**: Adjusts the red channel.
    - **Example**: `red=10`

23. **green**: Adjusts the green channel.
    - **Example**: `green=20`

24. **blue**: Adjusts the blue channel.
    - **Example**: `blue=30`

25. **highlights**: Adjusts the highlights.
    - **Example**: `highlights=-20`

26. **shadows**: Modifies the shadows.
    - **Example**: `shadows=10`

27. **maxHeight**: Sets the maximum height.
    - **Example**: `maxHeight=800`

28. **maxWidth**: Sets the maximum width.
    - **Example**: `maxWidth=600`

29. **onCanvas**: Places the image on a canvas.
    - **Example**: `onCanvas=true`

30. **canvasBorder**: Adds a border around the canvas.
    - **Example**: `canvasBorder=10`

31. **padding**: Adds padding around the image.
    - **Example**: `padding=10`

32. **bgColor**: Sets the background color.
    - **Example**: `bgColor=green`

33. **canvasBlur**: Applies a blur effect to the canvas.
    - **Example**: `canvasBlur=30`

34. **canvasZoom**: Zooms in on the canvas.
    - **Example**: `canvasZoom=1`

35. **watermarkUrl**: Adds a watermark to the image.
    - **Example**: `watermarkUrl=https://www.example.com/watermark.png`


### Sending Query String Parameters to the Source

To pass query string parameters to the origin/source, prefix them with `sqs-`. For example, if you want to send a version parameter to the origin, use `sqs-ver=1.2`. This will be converted to `ver=1.2` when making the request to the source.

**Example:**
Requesting
`https://mydomain.com/image/mytestimage.jpg?sqs-ver=1.2`
will result in a source query:
`ver=1.2` being sent to the origin.

### Example URLs with Parameters

1. **URL with multiple parameters**:
<a href="https://marlin.services.utility-server.com/utilsvrmarlin/sample2.jpeg?maxheight=400&maxwidth=400&rotate=90&watermarkUrl=https://utility-server-public.s3.ap-south-1.amazonaws.com/watermark.png" target="_blank">
<img src="https://marlin.services.utility-server.com/utilsvrmarlin/sample2.jpeg?maxheight=400&maxwidth=400&rotate=90&watermarkUrl=https://utility-server-public.s3.ap-south-1.amazonaws.com/watermark.png" /><br />
   https://marlin.services.utility-server.com/utilsvrmarlin/sample2.jpeg?maxheight=400&maxwidth=400&rotate=90&watermarkUrl=https://utility-server-public.s3.ap-south-1.amazonaws.com/watermark.png
</a>

2. **URL with basic parameters**:
<a href="https://marlin.services.utility-server.com/utilsvrmarlin/sample3.jpg?height=500&width=500&fit=inside" target="_blank">
<img src="https://marlin.services.utility-server.com/utilsvrmarlin/sample3.jpg?height=500&width=500&fit=inside" /><br />
   https://marlin.services.utility-server.com/utilsvrmarlin/sample3.jpg?height=500&width=500&fit=inside
</a>

### Sample Images

**Sample Image 1**:
   - <a href="https://utility-server-public.s3.ap-south-1.amazonaws.com/sample1.jpg" target="_blank"><img src="https://utility-server-public.s3.ap-south-1.amazonaws.com/sample1.jpg" width="500"></a>

**Sample Image 2**:
   - <a href="https://utility-server-public.s3.ap-south-1.amazonaws.com/sample2.jpeg" target="_blank"><img src="https://utility-server-public.s3.ap-south-1.amazonaws.com/sample2.jpeg" width="500"></a>

**Sample Image 3**:
   - <a href="https://utility-server-public.s3.ap-south-1.amazonaws.com/sample3.jpg" target="_blank"><img src="https://utility-server-public.s3.ap-south-1.amazonaws.com/sample3.jpg" width="500"></a>

**Sample Image 4**:
   - <a href="https://utility-server-public.s3.ap-south-1.amazonaws.com/sample4.png" target="_blank"><img src="https://utility-server-public.s3.ap-south-1.amazonaws.com/sample4.png" width="500"></a>

**Watermark Sample Image**:
   - <a href="https://utility-server-public.s3.ap-south-1.amazonaws.com/watermark.png" target="_blank"><img src="https://utility-server-public.s3.ap-south-1.amazonaws.com/watermark.png"></a>

**Example of using a complex query**:
<a href="https://marlin.services.utility-server.com/utilsvrmarlin/sample1.jpg?bgColor=green&onCanvas=true&canvasBlur=10&width=2500&height=900&fit=fill&canvasZoom=2.5&canvasBorder=10&padding=10&rotate=0&watermarkUrl=https://utility-server-public.s3.ap-south-1.amazonaws.com/watermark.png" target="_blank">
<img src="https://marlin.services.utility-server.com/utilsvrmarlin/sample1.jpg?bgColor=green&onCanvas=true&canvasBlur=10&width=2500&height=900&fit=fill&canvasZoom=2.5&canvasBorder=10&padding=10&rotate=0&watermarkUrl=https://utility-server-public.s3.ap-south-1.amazonaws.com/watermark.png">
https://marlin.services.utility-server.com/utilsvrmarlin/sample1.jpg?bgColor=green&onCanvas=true&canvasBlur=10&width=2500&height=900&fit=fill&canvasZoom=2.5&canvasBorder=10&padding=10&rotate=0&watermarkUrl=https://utility-server-public.s3.ap-south-1.amazonaws.com/watermark.png
</a>