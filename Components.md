This is an add on to the Wiki page of the EJS method. We started learning about this in lecture and it seems to be an easier way to display things to the front end.

# EJS Partials
 Partials are like functions. Create more of them for each EJS need and you can change it at a later date without messing other things up.

## How to organize the EJS files

views/partials/
 -> navbar.ejs
 -> footer.ejs
 -> home.ejs

`<!-- views/partials/navbar.ejs -->`
    `<div class="header clearfix">`
        `<nav>`
            `<ul class="nav nav-pills pull-right">`
                `<li role="presentation"><a href="/">Home</a></li>`
            `</ul>`
            `<h3 class="text-muted">Node.js Blog</h3>`
        `</nav>`
    `</div>`

`<!-- views/partials/footer.ejs -->`
    `<footer class="footer">`
        `<p>© 90210 Lawyer Stuff.</p>`
    `</footer>`

