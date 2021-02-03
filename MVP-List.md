#  MVP List

(Website Name), a Flickr clone, is a photo sharing application that allows users to upload photos and albums as well as interact with photos via comments and tags.

### 1. Hosting on Heroku

### 2. Account creation, login, and demo login (2 days)
  + Users can sign up, sign in, log out
  + A demo user can be used to log in and try out the site
  + Certain features will be blocked unless logged in (uploading photos and commenting)

### 3. Photos (2-3 days)
  + This feature will have CRUD
  + Logged in users can upload photos
  + Users can view a page displaying photos
  + Logged in users can edit their existing posts
  + Logged in users can also delete their own photos

### 4. Albums (2 days)
  + Logged in users can create albums to nest their photos
  + Albums will display all the photos linked to that album

### 5. Comments (2 day)
  + A message icon will be displayed under a photo where users can click to comment
  + After clicking the icon all comments for the photo will be displayed
  + Only logged in users can comment on photos
  + Logged in users can delete their previous comments
  + Comments are linked to the user who posted the comment and to the photo the comment is on

### 6. Tags (1 day)
  + Users can add tags that describe their photo
  + Users cannot add tags to other user's photos
  + A tag will have many photos through a joins table
  + A photo will also have many tags through a joins table
  + Clicking on a tag will display all photos under that tag

### 7. Production README (0.5 days)

#### Bonus: Favorites
  + Users can favorite photos
  + A user can see all their favorited photos

#### Bonus: Follows
  + A user can follow another user
  + Users can view a page to see all of the photos from people they follow