# ## Welcome to the seattle-301d51 wiki!

# CSS Floats Explained By Riding An Escalator

Floats: Left and Right -Know which way you need the text to be on.

The Clear Property - If you're having an issue with floats not lining up this is most likely your fix. Look it up.
“clear:both”

# Don’t Overthink It Grids
Creating Columns

<div class="grid">
  <div class="col-2-3">
     Main Content
  </div>
  <div class="col-1-3">
     Sidebar
  </div>
</div>

Setting individual width
.col-2-3 {
  width: 66.66%;
}
.col-1-3 {
  width: 33.33%;
}

CodePen link https://codepen.io/chriscoyier/pen/eGcLw

# Responsive Web Design

https://learn.shayhowe.com/advanced-html-css/responsive-web-design/

Responsive vs. Adaptive vs. Mobile
For some the term responsive may not be new, and others might be even more acquainted with the terms adaptive or mobile. Which may leave you wondering what exactly is the difference between all of them.

Responsive and adaptive web design are closely related, and often transposed as one in the same. Responsive generally means to react quickly and positively to any change, while adaptive means to be easily modified for a new purpose or situation, such as change. With responsive design websites continually and fluidly change based on different factors, such as viewport width, while adaptive websites are built to a group of preset factors. A combination of the two is ideal, providing the perfect formula for functional websites. Which term is used specifically doesn’t make a huge difference.

Mobile, on the other hand, generally means to build a separate website commonly on a new domain solely for mobile users. While this does occasionally have its place, it normally isn’t a great idea. Mobile websites can be extremely light but they do come with the dependencies of a new code base and browser sniffing, all of which can become an obstacle for both developers and users.

Flexible Grids

Resolution Media Feature- @media print and (min-resolution: 300dpi) {...}




