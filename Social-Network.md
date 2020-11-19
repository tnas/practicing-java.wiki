For this assignment, you'll be building two feeds of user-generated content.

**The logged in user**

For both feeds, you'll need to select a user for whom the feeds will be. We can call this the "logged in user", in the sense that this is the user that's logged into our app and we're presenting the feeds to.

The logged in user can be any user in your system; you can choose the first user in your list, or the last, or a random, or anything else you'd like. Please keep in mind I'll change the list of users and posts as I test your app, so don't hard-code a user's name or something similar. 

**The main feed**

The main user feed is simply a feed of the content posted by all users that the logged in user follows/is friends with.

The content should be in order of posting: e.g. if the following content exists, in this order:

Post 1 by user A

Post 2 by user A

Post 3 by user B

Post 4 by user C

Post 5 by user A

Post 6 by user D

and our logged in user follows user A and user C, they should see the posts in this order in their main feed:

Post 1 by user A

Post 2 by user A

Post 4 by user C

Post 5 by user A

**The recommended feed**

The recommended content feed is made up of the content posted by the logged in user's "recommended users". The recommended users are the users that are followed/friends of the users that the logged in user is following/is friends with. 

(Users that the logged-in user follows are not recommended users, even if another user they follow follows them as well.)

In other words, if the logged in user follows users A and C, and user A follows B and C, and C follows D and F, the logged in user's "recommended users" are B, D and F. 

**The assignment**

Display the logged-in user, the first 10 pieces of content from main feed, and the first 10 pieces of content from their recommended feed. 

You can stop displaying all users and all content.




