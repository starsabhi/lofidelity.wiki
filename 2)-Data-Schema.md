
![Screen Shot 2022-05-26 at 10 43 10 AM](https://user-images.githubusercontent.com/8154112/170545288-2d1c559e-7e18-4227-a86a-11ffdc90424f.png)


https://dbdiagram.io/

Note all tables have:
createdAt
updatedAt

```
table Users {
  id serial [pk]
  username varcharacter [not null, unique] //50,no space
  email varcharacter [not null, unique] //100
  hashedPassword varcharacter [not null]
  isArtist boolean [not null]
}

table Artists {
  id serial [pk]
  userId integer [not null]
  name varcharacter [not null, unique] //150
  genreId integer [not null] 
  location varcharacter [not null]
  artistUrl varcharacter [not null, unique]
  description text
  bgImageUrl varcharacter [not null]
  coverImageUrl varcharacter [not null]
  profileImageUrl varcharacter [not null]
}

Ref: "Artists"."userId" < "Users"."id"
Ref: "Artists"."genreId" < "Genres"."id"

table Genres {
  id serial [pk]
  name varcharacter [not null, unique]
}

table Albums {
  id serial [pk]
  artistId integer [not null]
  title varcharacter [not null] //255
  release date [not null]
  about text [null]
  imageUrl varcharacter [null]
  price float [null]
}

Ref: "Albums"."artistId" < "Artists"."id"

table Songs {
  id serial [pk]
  albumId integer [not null]
  title varcharacter [not null] //100
  trackNumber integer [not null]
  audioUrl varcharacter [not null]
}

Ref: "Songs"."albumId" < "Albums"."id"

table Tags {
  id serial [pk]
  name varcharacter [not null]
}

table JoinTaggings {
  id serial [pk]
  albumId integer [null]
  tagId integer [not null]
  artistId integer [null]
}

Ref: "Albums"."id" < "JoinTaggings"."albumId"
Ref: "Artists"."id" < "JoinTaggings"."artistId"
Ref: "Tags"."id" < "JoinTaggings"."tagId"

```
