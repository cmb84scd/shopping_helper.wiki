# Fourth Iteration
For the fourth phase of this app, I was just doing some tidying up of the codebase. This was mainly sorting quote marks as I had a mix of single and double but I just wanted to stick with one type. I also adjusted some of the URLs so that they weren't hardcoded and did a tiny bit of styling.

### What you can do
Nothing new added so this remains the same as at the end of the third iteration.

### How I did it
I methodically went through the files one by one and changed any double quotes to single quotes as well as changing any URLs that were hardcoded. I now call the URLs using either `products_url` or `products_path`, with the exception of one test where I also needed to add the user id to the URL and as yet I haven't worked out how to do this apart from hardcoding it. The majority of the changes were in the spec files as this was where I'd noticed I was being inconsistent with which type of quote mark I was using. I then tweaked the login and create user pages, so that the form is now on the right-hand side of the page.

### What's next.
Add the ability to create a shopping list using the products already stored in the database. Yes, the app works fine as it is but if you have 30 different products stored and only want to buy some of them, then it's not ideal.