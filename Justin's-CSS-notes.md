## Resources

great CSS resource: css-tricks.com

Great resource for free images: unsplash.com
free, commercial allowed, no attribution necessary!

http://paletton.com
great website for picking and matching colors that go well together

fonts.google.com
great resource for fonts,  can be easily added to your website with google api link provided (put link tag in the header)



## CSS Cheat Sheet

Reference:
*https://www.w3schools.com/cssref/css_selectors.asp
*https://css-tricks.com/almanac/

Cascading Style Sheets at the most basic level it indicates that the order of CSS rules matter. 


.class changes all elements in that class
class="classname active" gives you more granular control

#id changes the element of the id .id {} only one element of a given ID

* assigns all elements to given properties

element self explanatory. elements like p, h2, etc

element, element this takes all elements of each type. 

element1 element2 select all element2's that are inside an element1
element1 > element2 select all element2's that have a parent of element1
element1 + element2 select any element2 that is exactly after element1 
:hover this happens when you hover your mouse over
:last-child
:first-child
!important (not recommended) overrides css rules


What seletors win out in the cascade depends on:
-Specificity good resource: specificity.keegan.st
-Importance
-Source Order

## Text and Font
text-decoration:: (underline or line-through)
text-tranform: :uppercase or lowercase
line-height: (number of pixels spacing between lines)
font-style: (italic)
font-weight: (100-900 or 'bold')
font-size: (percentage)
font-family: (which font, if multiword font, use quotes. comma between fonts: if computer doesn't have first font, use second)
You can include font with your file
Or, you can include google font. 
fonts.google.com
There are directions with the font for including downloading the file with the website. This does slow down your site slightly because it has to download that font before loading the site 

## Images
<img src="URL" width="200px" height="200px" style="float: right">
float allows image to float right or left and let text wrap. Use only with images in general
After using float use: 
clear:both;
or everything will keep floating and wrapping for the remainder of the site

## Box Model
![Box Model](https://www.washington.edu/accesscomputing/webd2/student/unit3/images/boxmodel.gif)

/*this will display objects in the element in a row*/
display: inline-block; 
/*sets border style*/
border: 5px solid rgba(12, 84, 127, .5);
/*sets padding (space between elements and border)*/
padding: 5px;
/*or set padding to top right bottom left respectively*/
padding: 5px 100px 5px 100px;
/*create space outside border from other elements*/
margin: 20px;
/*same thing where you can do top right bottom and left respectively*/

## px vs em vs rem
font size can be in px (pixels) as we've seen already. 
We can also use em to mean how many times the size of the containing element. 
Example: 
p {
font-size: 20px;
}
span {
font-size: 2em;
}

<p><span>Lorem Ipsum</span>dolor sit amet,</p>
will result in the Lorem Ipsum being 40pixels in size
This is nice because it allows relative size assignment

REM is size in relation to root element (HTML in this case)
