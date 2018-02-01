great CSS resource: css-tricks.com

Great resource for free images: unsplash.com
free, commercial allowed, no attribution necessary!

http://paletton.com
great website for picking and matching colors that go well together

fonts.google.com
great resource for fonts,  can be easily added to your website with google api link provided (put link tag in the header)



CSS Cheat Sheet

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
