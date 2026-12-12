# Traditional User-Interface Graphics

This page discusses aspects of the traditional design (up to about the year 2003) of user-interface visuals, such as button and border styles, icons, and mouse pointer graphics. User interfaces found in video games are outside the scope of this document.  Desktop wallpapers or patterns are also outside the scope; see my challenge on [**classic tiled wallpaper**](https://peteroupc.github.io/classic-wallpaper).

<a id=Contents></a>

## Contents

- [**Contents**](#Contents)
- [**Definitions**](#Definitions)
- [**Display Modes**](#Display_Modes)
- [**Button and Border Styles**](#Button_and_Border_Styles)
    - [**Colors for Button and Border Styling**](#Colors_for_Button_and_Border_Styling)
    - [**Traditional Button Styles**](#Traditional_Button_Styles)
    - [**Button and Border Drawing Challenge**](#Button_and_Border_Drawing_Challenge)
- [**Icons and Cursors**](#Icons_and_Cursors)
- [**Drawing Style**](#Drawing_Style)
- [**Animations**](#Animations)
- [**Flexible User Interface Graphics**](#Flexible_User_Interface_Graphics)
- [**Relevant Works**](#Relevant_Works)
- [**Worthy Mentions**](#Worthy_Mentions)
- [**License**](#License)
- [**End Notes**](#End_Notes)

<a id=Definitions></a>

## Definitions

In this document:

- A _graphic_ means a visual depiction in the form of data.  Graphics include _images_ and _vector graphics_.
- An _image_ is a graphic that is a rectangular array of pixel samples.  More generally, an image is as defined in [**"A Sprite Theory of Image Computing"**](https://alvyray.com/Memos/CG/Microsoft/5_sprite.pdf) by Alvy Ray Smith, but, in the present document, images are two-dimensional.
- A _vector graphic_ is a two-dimensional graphic in the form of geometric drawing commands (such as commands that draw lines or circles or fill polygons).  A 2-dimensional geometric model is one kind of vector graphic.
- A graphic is _black-and-white_ if its colors are limited to black and white, with no intermediate mixture of black and white.  Transparent pixels don't affect whether a graphic is black-and-white.
- A _display mode_ is a way to set up a computer display to show graphics.
- _Screen resolution_ gives the number of columns and rows of pixels (point samples) a display mode can effectively show.  For example, if a display mode's screen resolution is 320 &times; 200, it can show 320 columns and 200 rows of pixels.[^1]
- _Pixel density_ gives a display mode's horizontal and vertical pixel spacing, each in pixels per inch.[^2]
- An _icon_ is a small graphic that represents a computer program, document, resource, or command.
- A _cursor_ is a small graphic that represents the mouse pointer on a computer display.
- The abbreviation _bpc_ stands for bits per color component, also known as bits per color channel.
- _Window borders_ are the outer edges of desktop windows.
- Text box borders are also known as "field borders".
- _Status field borders_ are the edges of inner boxes found in a _status bar_, which can appear on the bottom of some desktop windows.
- _Grouping borders_ are the outer edges of areas that bring together several user-interface elements, such as checkboxes or option buttons ("radio buttons") with a common purpose; grouping borders also serve as horizontal bars that separate parts of a drop-down menu.
- _System colors_ are colors intended for drawing buttons, borders, and other elements of a graphical user interface.
- _Dithering_ is the scattering of colors in a limited set to simulate colors outside that set.

<a id=Display_Modes></a>

## Display Modes

Some display modes follow, along with their screen resolutions and commonly implemented pixel densities:

- VGA's (IBM Video Graphics Array)[^3] 640 &times; 480 16-color display mode: 96 horizontal and vertical pixels per inch.
- IBM Enhanced Graphics Adapter's (EGA)[^4] 640 &times; 350 16-color display mode: 96 horizontal and 72 vertical pixels per inch.
- IBM Color/Graphics Monitor Adapter's (CGA)[^5] 640 &times; 200 2-color display mode: 96 horizontal and 48 vertical pixels per inch.

An image can be adapted for display modes with pixel densities that differ from the VGA mode just given (which is the usual one in the mid-1990s) by scaling the image's width, height, or both.  For example, a 300 &times; 300 image, when adapted for the EGA mode, becomes a shrunken 300 &times; 225 image (the height becomes 72/96 = 3/4 of the original height).  If a display mode's horizontal and vertical pixel spacing are equal, one way to find an appropriate scaling factor for images is to divide the mode's pixels per inch by 96 (or whatever value of pixels per inch is the "normal" one); examples of such a factor are 1.25 (for the pixel density 1.25 to 1; IBM 8514/a), 2 (for high-pixel-density displays), and 3 (for very-high-pixel-density displays).

More generally, units similar to the spacing from one pixel to another may be employed as units of measure for user-interface elements, for design purposes to promote right-sized user interfaces.  Examples include [**_dialog box units_**](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-getdialogbaseunits) (which depend on the font in which text is rendered) and [**_effective pixels_**](https://learn.microsoft.com/en-us/windows-hardware/design/component-guidelines/guidance-for-rounded-display-bezels) (which depend on the kind of display and its size, among other things).

<a id=Button_and_Border_Styles></a>

## Button and Border Styles

This section discusses the traditional drawing style for buttons and the borders around those buttons and other user-interface elements.

<a id=Colors_for_Button_and_Border_Styling></a>

### Colors for Button and Border Styling

The following are examples of system colors for drawing buttons and borders.  They correspond to the default values for the "Windows Standard" color scheme in Windows 95. The colors given are red&ndash;green&ndash;blue colors with components ranging from 0 through 1.

- Button face color (by default, (192/255, 192/255, 192/255)<span style='background:rgb(192,192,192);border:1px black'>&nbsp;&nbsp;&nbsp;</span>).
- Window frame color (by default, (0,0,0)<span style='background:rgb(0,0,0);border:1px white'>&nbsp;&nbsp;&nbsp;</span> or black).
- Button highlight color (by default, (1,1,1)<span style='background:rgb(255,255,255);border:1px black'>&nbsp;&nbsp;&nbsp;</span> or white).[^6]  Often, this is a lighter version of the button face color.
- Button shadow color (by default, (128/255, 128/255, 128/255)<span style='background:rgb(128,128,128);border:1px black'>&nbsp;&nbsp;&nbsp;</span>).   Often, this is a darker version of the button face color.
- Button "light" highlight color (by default, (192/255, 192/255, 192/255)<span style='background:rgb(192,192,192);border:1px black'>&nbsp;&nbsp;&nbsp;</span>).[^7]  Often, this is either the button face color or comes between the highlight and face colors.
- Button dark shadow color (by default, (0,0,0)<span style='background:rgb(0,0,0);border:1px white'>&nbsp;&nbsp;&nbsp;</span> or black).[^7]  Often, this is either the window frame color or a darker version of the button shadow color.

User-interface conventions other than Windows 95 may use only a subset of these system colors or derive some of them (such as the highlight or shadow color) from a base color (such as the button face color).[^8]

This discussion does not apply to black-and-white button graphics.  For example, button graphics in Mac OS versions before 8.0 and in Windows 1.x and 2.x were of that kind.

<a id=Traditional_Button_Styles></a>

### Traditional Button Styles

The following appearances are traditionally seen in ordinary buttons:

- _Monochrome appearance_: The button's text and icons are drawn using the button shadow color instead of its normal colors, but with transparency and opacity in the label preserved.
- _Embossed appearance_: The button's text and icons are drawn&mdash;

    - using the button highlight color instead of its normal colors, then
    - using the button shadow color instead of its normal colors and offset 1 unit upward and 1 unit to the left,

    in each case with transparency and opacity in the label preserved.
- _Unavailable appearance_: The button's text and icons have an _embossed appearance_ [^9], are drawn with 50% opacity, or are drawn such that only every other pixel is rendered in a checkerboard pattern.
- _Mixed appearance_: The button's inner background is drawn&mdash;

    - such that the button face color and the button highlight color alternate every other pixel in a checkerboard pattern, or
    - as a single color that's a mixture of the button face color and the button highlight color.

The following is typical in buttons found in Windows versions 3.0 and 3.1 [^10], Windows 95 [^9], and applications for these systems:

- For the pressed button style, the button's text and icons are shifted one unit to the right and one unit down, compared to the unpressed style.

The following ways to draw buttons, default buttons, and toolbar buttons are typical in Windows 95 [^9] and applications for it:

- The mixed value style tends to be drawn as the unpressed variant, except the button's text and icons have a _monochrome appearance_ and its inner background has a _mixed appearance_.
- The unavailable style tends to be drawn as the unpressed variant, except the button's text and icons have an _unavailable appearance_.
- For the option-set style, the button tends to be drawn as the normal pressed variant, except:
    - For the unpressed style, its inner background has a _mixed appearance_. [^11]
    - For the unavailable style, its text and icons have an _unavailable appearance_.

In Presentation Manager and in System 7 of the Macintosh Operating System [^12], to render a button in the unavailable style, the entire button (including text, icons, and borders) is drawn such that only every other pixel is rendered in a "checkerboard" pattern.

Traditionally, the three-dimensional effects of buttons, icons, and other user-interface elements are based on a light source shining from the upper left. [^9] [^13]

<a id=Button_and_Border_Drawing_Challenge></a>

### Button and Border Drawing Challenge

Here is a challenge.  Write computer code (released to the public domain or licensed under the Unlicense) to draw the following ways to style borders and buttons:

- Window border, text box border, status field border, and grouping border.
- The following elements in the unpressed, pressed, and unavailable ("disabled" or "inactive") appearances:
    - Buttons in normal, "option-set", and mixed-value ("indeterminate" or "third state") states.
    - Buttons selected by default in normal, "option-set", and mixed-value states.
    - Toolbar buttons in normal, "option-set", and mixed-value states.
    - Checkboxes when unset ("unchecked" or "unticked"), when set ("checked" or "ticked"), and in mixed-value state.
    - Option buttons ("radio buttons") when unset, option buttons when set, sliders.
- Toolbar buttons in normal, mixed-value, and "option-set" states:  Hover style.
- Optionally, other user-interface elements (such as scroll bars and toggle switches).

Using only the following system colors and with some pixels or areas allowed to be transparent: the button face, window frame, button highlight, button shadow, button "light" highlight, and button dark shadow colors.  It is allowed to simulate more colors using these six system colors by means of dithering.

The border and button design should not employ trademarks, should be suitable for all ages, and must not involve the help of artificial-intelligence tools.  Moreover, the design should not be a mere copy of border and button appearances found by default in Windows or other operating systems.

The [**_desktopwallpaper.py_ file**](https://github.com/peteroupc/classic-wallpaper/blob/main/desktopwallpaper.py) in the `peteroupc/colorwallpaper` repository has some example code for border and button drawing.

<a id=Icons_and_Cursors></a>

## Icons and Cursors

An icon should come in a set of variations in color and dimensions:

- The same icon should be drawn as a black-and-white image, in up to 16 unique colors, and in up to 256 unique colors, and optionally with 8 bpc. (Transparent and "inverting" pixels don't contribute to the number of unique colors.  See note later.)  A traditional color choice for 16-color icons is the VGA palette[^14]\: <span style='background:rgb(0,0,0);border:1px black'>&nbsp;&nbsp;&nbsp;</span><span style='background:rgb(128,0,0);border:1px black'>&nbsp;&nbsp;&nbsp;</span><span style='background:rgb(0,128,0);border:1px black'>&nbsp;&nbsp;&nbsp;</span><span style='background:rgb(128,128,0);border:1px black'>&nbsp;&nbsp;&nbsp;</span><span style='background:rgb(0,0,128);border:1px black'>&nbsp;&nbsp;&nbsp;</span><span style='background:rgb(128,0,128);border:1px black'>&nbsp;&nbsp;&nbsp;</span><span style='background:rgb(0,128,128);border:1px black'>&nbsp;&nbsp;&nbsp;</span><span style='background:rgb(128,128,128);border:1px black'>&nbsp;&nbsp;&nbsp;</span><span style='background:rgb(192,192,192);border:1px black'>&nbsp;&nbsp;&nbsp;</span><span style='background:rgb(255,0,0);border:1px black'>&nbsp;&nbsp;&nbsp;</span><span style='background:rgb(0,255,0);border:1px black'>&nbsp;&nbsp;&nbsp;</span><span style='background:rgb(255,255,0);border:1px black'>&nbsp;&nbsp;&nbsp;</span><span style='background:rgb(0,0,255);border:1px black'>&nbsp;&nbsp;&nbsp;</span><span style='background:rgb(255,0,255);border:1px black'>&nbsp;&nbsp;&nbsp;</span><span style='background:rgb(0,255,255);border:1px black'>&nbsp;&nbsp;&nbsp;</span><span style='background:rgb(255,255,255);border:1px black'>&nbsp;&nbsp;&nbsp;</span>.
- The same icon should have dimensions 16 &times; 16, 24 &times; 24, 32 &times; 32, 48 &times; 48, and 64 &times; 64 pixels, and may be drawn in other dimensions to account for [**pixel density**](#display-modes). [^15]
- Although the 256- and 16-color icons should be specially drawn if feasible, it is allowed to derive those icons from 8-bpc and 256-color icons, respectively, through an automated method.

Traditionally, 32 &times; 32 icons with the VGA palette are the most common variation.

Cursors can follow the guidelines given earlier as well, but most cursors are traditionally in a single width and height, generally 32 &times; 32 pixels, except to account for [**pixel density**](#display-modes).

Icons and cursors can include transparent pixels, but should have no translucent (semitransparent) pixels except for 8-bpc icons and cursors.

> **Notes:**
>
> 1. Icon formats for OS/2 Presentation Manager and Microsoft Windows allow for icons and cursors with pixels that "invert" the background's existing colors.  Describing these icon formats here is beyond the scope of this page, but see the [**`imageformat` module documentation**](https://github.com/peteroupc/classic-wallpaper/blob/main/imageformat.html).
> 2. For 32-&times;-32 icons, the _Macintosh User Interface Guidelines_ (p. 237) recommend creating the black-and-white version, then the 256-color version, then the 16-color version from the 256-color version.

<a id=Drawing_Style></a>

## Drawing Style

In general, when user-interface graphics, including icons, cursors, and illustrations, are drawn using a limited number of colors, the following is observed.  The observations apply to graphics from 1995 to about 2003, unless noted otherwise.

- Before 2003 (and even before 1995):
    - Curves and straight line segments are drawn without smoothing by approximating them with points at integer coordinates and coloring the pixels at those points.
    - Straight line segments are horizontal, are vertical, or have a slope equal to an integer or 1 divided by an integer.  This can be achieved by drawing the line segment in equally sized steps.
    - There are no translucent (semitransparent) pixels.
- The three-dimensional (3-D) appearance of buttons and other objects in two-dimensional graphics supposes the presence of a light source shining from the upper left.[^9]
    - Graphics are drawn with a "black outline" on the bottom and right edges and with a "dark gray or other dark outline" on the other edges. [^16] [^17]
    - If a real-world object should have a 3-D look with a limited number of colors, that object is drawn in an isometric view (rather than straight on).[^18]  \(This doesn't apply to the edges of buttons.)
- Real-world objects depicted in user-interface graphics have an illustrative look with clean lines and curves rather than an abstract, pencil- or brush-drawn, highly realistic, or even _photorealistic_ look. [^19]
- From 1990 to about 2003, for graphics limited to the 16-color VGA palette[^14] or a palette with similar colors to that palette:
    - Areas are filled with either a single color in the palette or a dithered simulation of a single color outside that palette.
    - Color gradient fills (smooth transitions from one color to another) and simulations of color gradients are rare (and then especially in backgrounds of illustrations), if not avoided.
    - Dithering can be present, but it occurs less often than not.
         - _Ordered dithering_ occurs to simulate a single color.  In most cases, this simulation is in the form of an alternating checkerboard pattern of two colors.  Most dithering is ordered dithering.
         - _Error-diffusion dithering_ (such as Floyd&ndash;Steinberg dithering) occurs to simulate areas of multiple colors, such as color gradient fills or where the graphic is a color-reduced version of a photograph.  This dithering occurs only if the graphic is a black-and-white image or an image that is 64 &times; 64 pixels or larger.
- Color gradient fills, if present on graphics with 17 to 256 colors, are subtle.
- Icons:
    - Before 1990, icons are limited to the two colors black and white, with optional transparency.[^20]
    - Before 1996, black-and-white icons from which a color version is derived do not use shading or hatch patterns to mimic shadows or single colors.[^21]
    - Icons with more than 32 colors are rare; more than 64 colors, very rare.
    - Icons for toolbars, menu items, and the like do not behave like typographic symbols (dingbats), unlike the tendency in the late 2010s. For example, they are not designed in the same way as letters and digits in typography; they can be colored; and they have less harmony with accompanying text than such symbols as the at-sign `@`.[^22]
    - Larger versions of originally 32 &times; 32 icons (for example, the 48 &times; 48 version) appear the same as the  original icon but with finer but nonessential detail.[^23]
    - From 1990 to about 2003, dithering is generally used only to simulate a single color, and mostly in cases where the colors available cannot be freely chosen (for example, the colors are limited to black and white, or they must come from the VGA palette). In colored icons, error-diffusion dithering is not used.[^24]
- Cursors:
    - Most cursors are limited to the two colors black and white, with optional transparency.[^20]
    - Before 1990, cursors do not have colors other than black and white.
    - From 1990 to about 2003, cursors with colors other than black and white are rare, and cursors with more than 32 colors are very rare.  From 1995 to about 2003, cursors with colors limited to the VGA palette become more common, especially infrequently seen cursors such as the busy-wait cursor.
    - Before 2003, and even before 1995, each shape of a black-and-white cursor is generally either white with a black outline (approximated with integer coordinates) or vice versa, to make the cursor easy to see over any background.
    - From 1990 to about 2003, dithering is generally used only to simulate a single color, and mostly in cases where the colors available cannot be freely chosen.  Error-diffusion dithering is not used.

> **Notes:**
>
> 1. After about 2003, user-interface graphics tend to be 8-bpc images (with or without translucent pixels) and are less interesting to discuss here, as 16- and 256-color versions are often made from those images through dithering or similar techniques.
> 2. Starting about 1998 and through much of the first decade of the 21st century, there are what I call "novelty cursors" with the following design: a 32-bit icon with the drawing style given in this section, and a small cursor shape superimposed on it.  Usually, this small cursor shape is half the size of an ordinary cursor and is either the traditional cursor arrow or a "corner triangle".  Novelty cursors of this kind can be animated, though the cursor shape is left static.  Many novelty cursors have up to 16 unique colors; the more colors a cursor has, the less often it is found.  Generally, novelty cursors have no more than 256 colors, and many of them are limited to the so-called "safety palette".[^54]

In general, from about 1990 to about 1997, user-interface text was drawn in one color only and rarely had smoothed edges; the edges were smoothed only if the display mode can show more than 256 colors at a time.  In fancier ways to show text, a "shadowed" text look was often achieved using multiple shifted renderings of the text in a single color (for example, from one unit upward and leftward to three units downward and rightward) followed by an unshifted rendering in the base color or pattern.[^25]  But new applications should avoid having text in icons, cursors, and other images. An example of shadowed text follows:

![**The word "Sample" in blue, shadowed above by gray and below by black.**](shadowed.png)

New user-interface graphics with limited colors ought to be designed as vector graphics from the start, even if they are meant to resemble the drawing style given in this section when in their original size.[^26]  Existing images that function like icons should be [**converted to vector graphics**](https://peteroupc.github.io/classic-wallpaper/docs/pixeltovector.html) if they are simple enough.

<a id=Animations></a>

## Animations

Although Windows 95 and later versions have an _animation control_ for displaying silent movie files (in this case, files in the audio-video-interleaved format) that are limited to 256 colors, this control appears to be rarely used.  For animations made of images, alternatives to movie files include storing those images as separate image files or arranging them in a row or column of a single image file (in either case with transparent pixels marked with a color not present in the animation's frames). [^27]  The source code file [**_desktopwallpaper.py_**](https://github.com/peteroupc/classic-wallpaper/blob/main/desktopwallpaper.py) has a method, named `writeavi`, to write movie files.

<a id=Flexible_User_Interface_Graphics></a>

## Flexible User Interface Graphics

For a high degree of flexibility, new graphical user interface systems should allow for the following:

- Designing icons, cursors, and other user-interface elements in the form of [**vector graphics**](https://peteroupc.github.io/classic-wallpaper/docs/pixeltovector.html) if desired.
- Having certain shapes in vector graphics be filled with system colors, the values of which are user-defined (such as a button face color or button highlight color), and drawing lines and curves in such graphics with system colors.
- Designing user-interface elements as images or vector graphics whose colors are limited to black, white, and mixtures of black and white (grays), where the system replaces each such color in the image or graphic with the corresponding color in a color gradient involving one or more system colors.
- Drawing the same icon, cursor, or graphic&mdash;
    - in multiple variations in size (width, height, or both), each with a different level of detail (where the system is expected to use a shrinking of the smallest available graphic that's larger than the requested size, if the requested size is not available), even in the case of [**vector graphics**](https://www.haiku-os.org/docs/userguide/en/applications/icon-o-matic.html) [^28], and
    - with a different maximum number of unique colors (such as 2, 8, 16, 256, or 2<sup>24</sup> colors).
- Animation of icons and cursors.

Given a graphic with multiple variations (such as in size, colors, or being a vector graphic), a system could then choose or synthesize the appropriate version of that graphic depending on the current display mode's pixel density and which colors the mode can show.  (For example, a vector graphic could be scaled up for high-pixel-density display modes, or a 256-color icon could be dithered to the VGA palette[^14] if the display mode can show only colors in that palette.)

<a id=Relevant_Works></a>

## Relevant Works

There are many books and other works that discuss design matters on traditional user interfaces.[^29] [^9] [^30] [^31] [^32] [^33] [^34] [^35] [^36] [^37] [^38] [^39] [^40] [^41] [^42] [^43] [^44] [^45] [^46] [^47] [^48] [^49] [^16] [^50] [^51] [^52]

<a id=Worthy_Mentions></a>

## Worthy Mentions

- The `QLCDNumber` interface element, from the Qt framework, displays a number in a form resembling seven-segment displays.  The number's digits are vector graphics, not images, and `QLCDNumber` supports a drawing mode where the upper and left-hand outlines are drawn in a lighter color than the lower and right-hand outlines.
- The [**Motif interface toolkit**](https://github.com/fjardon/motif) generates four kinds of system colors from a background color: a selection color, a foreground (text) color (which is either black or white), an upper shadow color, and a lower shadow color (generally darker than the upper shadow color), using an algorithm like the following that depends on the background color. [^53]

    1. First, calculate the background color's "brightness".  If _r_, _g_, and _b_ are the color's red, green, and blue components, and each component is from 0 through 1, the "brightness" is $(3/4)\times ((r+g+b)/3) + (1/4)\times(0.3\times r+0.59\times g+0.11\times b)$.
    2. Next, the foreground color is found.  This color is "black" (0,0,0) if the brightness is greater than a foreground threshold (0.7 by default); otherwise the color is "white" (1,1,1).
    3. Now the selection color, the lower shadow color, and the upper shadow color are calculated.  Initially, all three colors equal the background color.
        - If the brightness is less than a _dark threshold_ (0.2 by default), then the three colors are boosted by 0.15, 0.3, and 0.5, respectively.
        - Otherwise, if the brightness is greater than a _light threshold_ (0.93 by default), then the three colors are toned down by 0.15, 0.4, and 0.2, respectively.
        - Otherwise, the selection color is toned down by 0.15; the lower shadow color is toned down by 0.6&minus;0.2&times;brightness; and the upper shadow color is boosted by 0.5&minus;0.1&times;brightness;.
        - To "boost" a color by _x_ means each component of that color (red, green, or blue) is: _component_+(1&minus;_component_) &times; _x_.
        - To "tone down" a color by _x_ means each component of that color (red, green, or blue) is: _component_ &minus; _component_ &times; _x_.

<a id=License></a>

## License

Any copyright to this page is released to the Public Domain.  In case this is not possible, this page is also licensed under the [**Unlicense**](https://unlicense.org).

<a id=End_Notes></a>

## End Notes

[^1]: This definition disregards whether a display shows an image using interlacing (for example, alternating between showing only odd rows and only even rows) or a progressive-scan method (all rows are displayed each frame).

[^2]: These two values for pixel density need not match the true pixel density of a particular computer display.  For example, the drivers that come with Windows version 3.x employ a pixel density that is greater, on average, than the true one to aid readability of text (chapter 14 of Petzold 1990).<br>Moreover, two display modes with the same screen resolution can differ in their pixel density, even if both are meant for displays with the same aspect ratio.  For example, a 320-&times;-200 display mode can have 40 or 48 vertical pixels per inch, even if both are intended for displays with the 4:3 aspect ratio typical in 2000 and earlier.

[^3]: Discussed, for example, in Cockerham, J.T., "VGA: Evolutionary Half Step", _PC Tech Journal_, August 1987.

[^4]: IBM Corp., _IBM Enhanced Graphics Adapter_, Aug. 2, 1984.

[^5]: IBM Corp., _IBM Color/Graphics Monitor Adapter_, undated.

[^6]: In Windows, this color was first supported in version 3.1.  In the Foundation Class Library's implementation of toolbars, this color is fixed to the white color; see MFC Technical Note TN031, "Control Bars".

[^7]: In Windows, this color was first supported in the Win32 interface, and so was not available in Windows 3.1 or earlier.

[^8]: Examples include the Motif toolkit (see the section "Worthy Mentions") as well as [**Windows 10 and Windows 11**](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-getsyscolor).

[^9]: _The Windows Interface Guidelines for Software Design_, Microsoft Press, 1995. ISBN 1-55615-679-0.  This guide applies to Windows 95 and Windows NT 4.0.

[^10]: By default in Windows versions 3.0 and 3.1, buttons possessed a 3-D look (in that they appear to have depth or elevation), but not other interface elements.  The article "Adding 3-D Effects to Controls" describes a library for these versions that gives 3-D appearances to more places in an application.

[^11]: In this case, if the button is a toolbar button with a thin border, the button's inner background involved in the mixed-value appearance has an inner outline colored in the button face color.

[^12]: _Macintosh Human Interface Guidelines_, p. 207 (according to which the system font in System 7 of the Macintosh Operating System was designed to be legible even when rendered this way).

[^13]: _Macintosh Human Interface Guidelines_, p. 232.

[^14]: The VGA palette has 16 colors, each of which is one of the following (where each color in the palette is a red&ndash;green&ndash;blue color with components ranging from 0 through 1): light gray, that is, (192/255, 192/255, 192/255); or each color component is 0 or 1; or each color component is 0 or 128/255.<br>Windows CE before version 4.1 also supported four-color icons in a 2-bit-per-pixel format, where the colors tend to be the following four colors of the VGA palette: black or (0,0,0), white or (1,1,1), light gray, and dark gray or (128/255,128/255,128/255) ("Display Buffer Formats", _Windows CE Device Driver Kit_).<br>A Windows color icon file can store an icon limited to 8 colors, but still in the 4-bit-per-pixel format, separately from 16-color icons in that format (Petzold, chapter 8), but such an 8-color icon is rarely seen in practice.  Indeed, before version 3.0, the Windows EGA and VGA video drivers supported only eight logical colors rather than sixteen (Petzold, ch. 14), and there were no standard Windows color icon and bitmap file formats.  (In addition, the Japanese computers PC-8801 and PC-9801 were equipped with eight-color video cards.) A traditional color choice for 8-color icons was a table of eight colors where each color component is 0 or 1.<br>The EGA video driver for Windows version 3.1 supports 16 logical colors, but only 15 "physical" colors: the VGA palette is used, except the logical color light gray is missing and often replaced with a dithered mixture of dark gray and "white" (which is one possible way to adapt images colored using the VGA palette to the EGA driver).<br>Moreover, the 16-color palette found in practice in Windows icons can differ slightly from the VGA palette.  For example, in the Windows version 3.1 system palette, “the low-intensity system color values for the VGA \[driver\] are different from those for the \[IBM\] 8514 \[video driver\]” (Windows 3.1 SDK, Programmer’s Reference Volume 1, section 23.2.2), but how exactly they differ is not set forth in any article, as far as I am aware.

[^15]: [**Modern guidelines**](https://learn.microsoft.com/en-us/windows/apps/design/iconography/app-icon-construction) recommend a 256 &times; 256 icon among the sizes they recommend.  Toolbar icons are traditionally offered in 16 &times; 16 (or 16 &times; 15; see MFC Technical Note TN031, "Control Bars") and 20 &times; 20.  The standard icon sizes in OS/2 Presentation Manager are 16 &times; 16, 20 &times; 20, 32 &times; 32, and 40 &times; 40 ("Bitmap File Format", in _Presentation Manager Programming Guide and Reference_); sometimes larger icons such as 64 &times; 64 occur.  In _The Windows Interface Guidelines for Software Design_ (Windows 95), the recommended icons were 16 &times; 16 in 16 colors, and 32 &times; 32 in 16 colors, and 48 &times; 48 in 256 colors (large version of desktop icon; see _Win32 Programmer's Reference_).

[^16]: [**"Creating Windows XP Icons"**](https://learn.microsoft.com/en-us/previous-versions/ms997636%28v=msdn.10%29) (Microsoft Learn), July 2001.

[^17]: Similar advice was also given in _The Microsoft Windows User Experience_. <br>Before 1995 the icon outline tended to be black on all edges (see, for example, _Macintosh Human Interface Guidelines_, p. 239). And icons seen in Windows 3.0 (as opposed to version 3.1) tended to be drawn over a _drop shadow_, more specifically a dark gray silhouette of the icon, which silhouette is offset down and to the right by two units.

[^18]: This is evident in the graphics (also known as _watermarks_) of Windows 95's wizards, which are drawn in a teal background (color (0,128/255,128/255)) and show one or more computing devices in a three-dimensional, often rectangular appearance, and where, although there is internal shadowing, no shadow is cast on the teal background.  But computer monitors may still be drawn straight on in order to accentuate what the monitor is showing.

[^19]: Adventure games developed by Sierra On-Line in the early 1990s are well known to employ essentially simple lines and flood fills in their illustrations.  (A _flood fill_ is a way to fill a colored area that is surrounded by other colors.) Windows 95 wizard watermarks are also of this style, essentially, except that the use of black outlines, as opposed to outlines of other colors, is rarer and less systematic.

[^20]: The only icons and cursors supported by Windows versions before Windows 3.0 (in 1990) were limited to the two colors black and white.

[^21]: _Macintosh Human Interface Guidelines_, p. 263.

[^22]: Exceptions are found in the [**_Marlett_**](https://learn.microsoft.com/en-us/typography/font-list/marlett), [**_Wingdings_**](https://learn.microsoft.com/en-us/typography/font-list/wingdings), and [**_Webdings_**](https://learn.microsoft.com/en-us/typography/font-list/webdings) symbol fonts in Microsoft operating systems.

[^23]: See also _Macintosh Human Interface Guidelines_, p. 233, which discusses deriving smaller icons from larger ones (in this case, 16 &times; 16 icons from 32 &times; 32 ones).

[^24]: A notable exception is found in Windows 98's 256-color folder icons.

[^25]: For example, see the discussion on buttons in the _ RIPscrip Graphics Protocol Specification_ developed by the now-defunct TeleGrafix (for example, version 1.54 from July 1993). This specification was designed for building graphical user interfaces for online bulletin board systems under the EGA display mode.  Besides RIPscrip, though, many videotex systems (information exchange systems involving a video screen) in the 1980s and early 1990s did not support displaying images or line drawings in addition to text; an exception is CSA T500-1983/ANSI X3.110-1983, the North American Presentation Layer Protocol Syntax (for an overview see the series of articles titled "NAPLPS: A New Standard for Text and Graphics" in _BYTE_, February 1983, March 1983, April 1983, and May 1983).

[^26]: I am reminded of the way textures were created for the modern game _QUOD_ by "Daivuk": they were stored as editing commands such as bevels, sunken areas, and tiling.

[^27]: _The Microsoft Windows User Experience_ considers an animation to be fluid only if it runs at 16 or more frames per second.  For an example of an animation in the form of a single image file, see Herman Rodent, "Animation in Win32", Microsoft Developer Network, Feb. 1, 1994.

[^28]: For example, an image can be drawn with four variations in width and height: 32 &times; 32, 40 &times; 40, 32 &times; 24, and 32 &times; 16 pixels.  Multiple sizes and vector versions of a graphic are useful for several reasons, including:<br>(1) to accommodate different display modes and pixel densities;<br>(2) to render parts of the graphic more crisply, especially if their [**smallest feature would measure less than twice the spacing between pixels**](http://rastertragedy.com/RTRCh1.htm).<br>They are useful for toolbar icons, for example, especially nowadays where the icon style is a single-color filled outline akin to a typographic symbol.  Indeed, even 16-&times;-15-pixel images often used as toolbar icons are, in many cases, ultimately vector graphics consisting of polygons and simple line segments.

[^29]: _The Microsoft Windows User Experience_, which applies to Windows 98 and Windows 2000.

[^30]: "Wizard 97" (1999) and "Backward Compatible Wizard 97", part of the Windows Platform SDK, April 2000.

[^31]: [**Matt Saettler, "Graphics Design and Optimization"**](https://scholar.google.com/scholar?q=Matt+Saettler,+Graphics+Design+and+Optimization), Multimedia Technical Note (Microsoft), 1992.

[^32]: [**W. Cherry and K. Marsh, "Adding 3-D Effects to Controls"**](https://scholar.google.com/scholar?q=W.+Cherry+and+K.+Marsh,+Adding+3-D+Effects+to+Controls), Technical Note (Microsoft), 1992-1993.

[^33]: Microsoft Knowledge Base article Q69079, "How to Give a 3-D Effect to Windows Controls".

[^34]: [**K. Brockschmidt, "A Primer on Designing Custom Controls"**](https://scholar.google.com/scholar?q=K.+Brockschmidt,+A+Primer+on+Designing+Custom+Controls), _Microsoft Systems Journal_ 7(2), March 1992.

[^35]: [**K. P. Welch, "Extending the Windows 3.0 Interface with Installable Custom Controls"**](https://scholar.google.com/scholar?q=K.+P.+Welch,+Extending+the+Windows+3.0+Interface+with+Installable+Custom+Controls), _Microsoft Systems Journal_ 5(4), July 1990.

[^36]: [**Kyle Marsh, "Implementing a Status Bar"**](https://scholar.google.com/scholar?q=Kyle+Marsh,+Implementing+a+Status+Bar), Technical Note (Microsoft), April 2, 1992.

[^37]: [**Kyle Marsh, "Creating a Toolbar"**](https://scholar.google.com/scholar?q=Kyle+Marsh,+Creating+a+Toolbar), Technical Note (Microsoft), December 31, 1992.

[^38]: The "Visual Design Guide" that came with Microsoft Visual Basic 3.0 Professional Edition.

[^39]: [**"Tip 53: Adding Three-Dimensional Effects to Visual Basic Controls"**](https://scholar.google.com/scholar?q=Tip+53+Adding+Three-Dimensional+Effects+to+Visual+Basic+Controls), Visual Basic Tips, April 10, 1995.

[^40]: _Common User Access: Basic Interface Design Guide_ and _Common User Access: Advanced Interface Design Guide_, which apply to Windows version 3.0 and Presentation Manager.

[^41]: Shiz Kobara, _Visual Design with OSF/Motif_, Addison-Wesley, 1991.

[^42]: _OSF/Motif Style Guide_ (releases 1.1, 1.2, and 2.0), and _OSF/Motif Widget Writer's Guide_.

[^43]: Microsoft Corp., _The Windows Interface: An Application Design Guide_, Microsoft Press, 1992.  ISBN 1-55615-384-8.  This guide applies to Windows version 3.1.

[^44]: _Motif Reference Manual_ (Volume Six B) and _XView Reference Manual_ (Volume Seven B), from the X Window System series published by O'Reilly & Associates.

[^45]: _Macintosh Human Interface Guidelines_, 1992 ([**https://doi.org/10.5555/573097**](https://doi.org/10.5555/573097)); Addison-Wesley, 1995 (ISBN 0-201-62216-5).

[^46]: _Mac OS 8 Human Interface Guidelines_ (addendum to _Macintosh User Interface Guidelines_), Sep. 2, 1997.

[^47]: [**"Color, Windows and 7.0"**](https://scholar.google.com/scholar?q=Color,+Windows+and+7.0), Apple Technical Note TB33, Oct. 1, 1992.

[^48]: [**E. Voas, "Appearance: Not Just Another Pretty Interface"**](https://scholar.google.com/scholar?q=E.+Voas,+Appearance+Not+Just+Another+Pretty+Interface), _develop_ (Apple), June 1997.

[^49]: [**J. Osborne, D. Thomas, "Working in the Third Dimension"**](https://scholar.google.com/scholar?q=J.+Osborne,+D.+Thomas,+Working+in+the+Third+Dimension), _develop_ (Apple), September 1993, describes the authors' suggestions for the three-dimensional appearance of buttons and certain other interface elements compatible with System 7 of the Macintosh Operating System.

[^50]: Commodore-Amiga, Inc., _Amiga User Interface Style Guide_, Addison-Wesley, 1991. Suggested to me by a Reddit community.

[^51]: C. Petzold, _Programming Windows: The Microsoft Guide to Writing Applications for Windows 3_, Microsoft Press, 1990.

[^52]: NeXT Computer Inc., _NeXTSTEP User Interface Guidelines_, Addison-Wesley, 1992. ISBN 0-201-63250-0.

[^53]: The resulting color may vary slightly from the one calculated by the Motif toolkit, because of rounding errors committed by that toolkit.

[^54]: The "safety palette", also known as the "Web safe" colors, consists of 216 colors that are uniformly spaced in the red&ndash;green&ndash;blue color cube.  Robert Hess's article "[**The Safety Palette**](https://learn.microsoft.com/en-us/previous-versions/ms976419(v=msdn.10))", 1996, described the advantage that images that use only colors in this palette won't dither when displayed by Web browsers on displays that can show up to 256 colors at once. (See also [**Wikipedia**](http://en.wikipedia.org/wiki/Web_colors). Dithering is the scattering of colors in a limited set to simulate colors outside that set.)
