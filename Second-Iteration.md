# Second Iteration

For the second phase of this app, I have done the Users CRUD. I also added some missing Products feature tests and some further layout adjustments to improve the user-friendliness of the app.

### What you can do

You can create an account, update your account details and delete your account. You can also view your account info but you do need to know the `id` from the `user table`.

### How I did it

Again, I used the `generate scaffold` command and now that I have a better understanding of what it generates, I found it easier this time around. I deleted the `#index` page from the controller and the view, as well as removed the route cos I don't want a list of all the Users visible to everyone! I was very pleased to work out both how to encrypt the password and how to do password confirmation. This did cause me some problems as I thought I had everything correct but the password confirmation wasn't working and I couldn't understand why. When I checked my local DB, I realised that the password also wasn't encrypting and it was only after checking a previous Rails project several times that I realised the problem. The password column in the DB is called `password_digest` but in the model, view and controller you just refer to it as `password` and then it works! Of course, you also need to add `has_secure_password` to the model.rb file and for password confirmation, you add `password_confirmation` to the user params in the controller and add a `password_confirmation` field to the user form view.

When tidying up and sorting out the tests, I realised I had missed a couple of `Product` feature tests as well as some missing expectations so I sorted all this out at the same time.

### What's next

The app is still usable but not very secure so the next step is to do sessions. This will allow the user to log in, logout and only see their data thus making the app much more secure as well as more usable.