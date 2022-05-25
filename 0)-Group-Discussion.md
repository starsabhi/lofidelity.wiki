# Bandcamp Clone

## App Name: loficamp

## Website Design/Flow:

- One simple navbar
- Splash page - rotates through artist profile photo
  - Login modal
  - Signup modal (as artist or as fan)
    - artist signup modal
    - fan signup modal
- Landing page
  - artist: artist page
  - fan: explore page
- Artist page - list of albums
- Album page - blur album cover as background
  - must add a song to an album
  - conditionally rendered inside artist page
- one simple footer

## FEATURES:

- Song FULL CRUD
- Album page FULL CRUD
- Artist page Partial CRUD
- Song player

- Bonus: User Profile page
- Bonus: Search Partial CRUD
- Bonus: Tags
- Bonus: Follows
- Bonus: Purchase (includes download song)

# User stories:

- non logged in users can browse entire website but just can't edit anything
- fan's have same permission non-logged in user (unless add purchasing, or follows)

## DATABASE SCHEMA:

- Users
  -include user photo
- Artists
  -unique name for urls
- Songs
  - must have albumId
- Albums
- Tags
- Tags_Albums

## DATABASE SEEDING:

- 5 artist pages
- 5 albums
- Is there an API?
- youtube content creators
- libraries of creative commons licensed music
- Older music might be in creative commons
- lo-fi has a ton of free stuff
