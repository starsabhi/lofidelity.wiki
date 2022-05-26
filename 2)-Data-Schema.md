
![Screen Shot 2022-05-26 at 10 43 10 AM](https://user-images.githubusercontent.com/8154112/170545288-2d1c559e-7e18-4227-a86a-11ffdc90424f.png)


https://dbdiagram.io/

Note all tables have:
createdAt
updatedAt

```
table Users {
  id serial [pk]
  username varcharacter [not null, unique]
  email varcharacter [not null, unique]
  hashedPassword varcharacter [not null]
  userType varcharacter [not null]
}

table Artists {
  id serial [pk]
  userId integer [not null]
  name varcharacter [not null, unique]
  genre varcharacter [not null, unique] 
  location varcharacter [not null]
  description text
  imageUrl varcharacter [not null]
}

Ref: "Artists"."userId" < "Users"."id"

table Albums {
  id serial [pk]
  artistId integer [not null]
  title varcharacter [not null]
  description text
  imageUrl varcharacter [not null]
  albumTypeId varcharacter [not null]
}

Ref: "Albums"."artistId" < "Artists"."id"

table AlbumTypes {
  id serial [pk]
  type varcharacter [not null]
}

table Songs {
  id serial [pk]
  albumId integer [not null]
  title varcharacter [not null]
  trackNumber integer [not null]

}

Ref: "Songs"."albumId" < "Albums"."id"

table Tags {
  id serial [pk]
  name varcharacter [not null]
}

table JoinAlbumsTags {
  id serial [pk]
  albumId integer [not null]
  tagId integer [not null]
}

Ref: "Albums"."id" < "JoinAlbumsTags"."albumId"
Ref: "Tags"."id" < "JoinAlbumsTags"."tagId"

```
