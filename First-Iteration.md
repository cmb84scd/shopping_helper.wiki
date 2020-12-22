# First Iteration

For the first phase of this app, I decided to do the Products CRUD as this ensured I very quickly had a Minimum Viable Product (MVP). I also added some basic styling and a navbar to help make it a bit more user friendly.

### What you can do

You can add products and the only required field is the product as you may well not know where it's located in the supermarket when you first add it. You can update the product when you have its location or when it moves, which supermarkets like to do! If for some reason you no longer buy a product you can delete it, which will help prevent unnecessary 'noise' in the app. Also, each product has it's own info page so you can view just one product at a time.

### How I did it

I opted to use the rails `generate scaffold` command as this gives you a ready-made CRUD app! I had used this once before but found the resulting output very confusing and I also thought there was a lot of unnecessary 'noise'. Part of this was because I didn't have enough time to properly delve into what the `generate scaffold` command gave you, thus I didn't understand what it was doing. After running the command and doing some tidying up of the tests (I used most of the generated tests but deleted the views tests and added feature tests instead), I spent some time understanding the parts that had previously confused me. I'm really glad I did as I learnt a lot from it and I now realise that what I thought was 'noise' is, in fact, the API. So, apart from all the code needed to have a working CRUD app, the command also creates the APIs needed for when you have a separate front end or for making a mobile app. It's a clever and time-saving command but only when you understand what it is doing, which I now do!

### What's next

At the moment although you can use the app, you can see everything so it's not secure. Thus, in the next iteration, I will do the User CRUD and once that's done, the iteration after will be login, logout and ensuring you can only see the items you have added. Once this is all done, the app will be much more secure and usable.