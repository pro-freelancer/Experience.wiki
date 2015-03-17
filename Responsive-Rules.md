I like to share the rules that we should adopt in future projects.
No desktop pixel , we should start to write responsive code to adopt on all view ports from the start.


Responsive font:
===============================
Target font / context = result

30px(target font) / 10px (browser default font) = 3 em;


H1 {
Font-size:3em (30px/10px)
}

The context is related to the parent font tag. Example of a link inside h1.
H1 a {
Font-size: (14px/30px)(target/30px(h1 is the context) = 0.46666667em; no need to round.
}


Relative values %
===================================

Remember our handy little formula:
Target/context = result

Example of a .site class that have the following.

.site {
Margin:40px auto;
Width:940px;
}

It should be .site {
Margin:40px auto;
Width:90% the full width 100% is 1000px as example
}


In case we need to put a side bar the good way of doing it is
.sidebar {
Float:left;
Text-align:center;
Width: instead of 350 should be (target 350) / (context 940) = (result 0.32446809/100)
}


Flexible margins
====================

When settings flexible margins on an element, your context is the width of the element’s container (Ethan Marcotte Responsive Web Design)
.content {
Margin-left:34.574468% (target 325px/ width 940px) = .34574468 /100
}

Flexible padding 
=====================

When setting flexible padding on an element context is the width of the element itself (Ethan Marcotte Responsive Web Design)
.content {
Padding:3.389830%; (target 325px/ context 940)= result .3389830 /100
}

The mobile first approach should focus on the most important things:
1-	Simplify content
2-	Prioritize layout
3-	Optimize user experience

Is responsive the same as Adaptive ?
All responsive are adaptive
Not all adaptive are responsive

Responsive designs provide continuity between contexts 
Responsive designs are protable and accessible (Ethan Marcotte)

Recap:
1-	Fluid layouts -> limitations with view port size
2-	Adaptive Design -> doen’t cover universal web
3-	Responsive Design -> flexible and universal


Responsive Media (Responsive Images and Retina Images)
Responsive image example
1-	Should save larger image ex 640x490
2-	User max-width img { max-width:100% }
3-	About img { width:29.6875%) same famous function Target/context = result

Retina image is measured between 1.5x to 2.x the pixel density. 
So do not double image size, should use media queries instead.

@media
Only screen and (-webkit-min-device-pixel-ratio:1.5),
Only screen and (min-device-pixel-ratio: 1.5) {
.logo {
Background-image: url(logo.png);
-webkit-background-size: 12px 16px; (width and height of the image
Background-size: 12px 16px;
}
}

Same thing for the ratio:2.0 we put the exact size so it will show according to the device


Microsoft is evil always have issues with responsive.
Prior to windows 7, poor max-width support
Specifically on firefox2 & ie7

Potful’s fixes for old browsers use these robust options
FitText to make font-sizing flebible: [http://fittextjs.com/]
Lettering.js for more robust control over your typography: [http://loetteringjs.com/]
Fitvids.js for flexible, responsive videos: [http://fitvidsjs.com/]
