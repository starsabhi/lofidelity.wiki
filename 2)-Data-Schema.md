xxxx



```
table Users {
  id serial [pk]
  username varcharacter [255, not null, unique]
  email varcharacter [255, not null, unique]
  hashedPassword varcharacter [255, not null]
  userType varcharacter [255, not null]
}

table Artists {
  id serial [pk]
  userId integer [not null]
  name varcharacter [255, not null, unique]
  genre varcharacter [255, not null, unique] 
  location varcharacter [255, not null]
  description text
  imageUrl varcharacter [255, not null]
}

Ref: "Artists"."userId" < "Users"."id"

table Albums {
  id serial [pk]
  artistId integer [not null]
  title varcharacter [255, not null]
  description text
  imageUrl varcharacter [255, not null]
  type varcharacter [255, not null]
}

Ref: "Albums"."artistId" < "Artists"."id"

table Songs {
  id serial [pk]
  albumId integer [not null]
  title varcharacter [255, not null]
}

Ref: "Songs"."albumId" < "Albums"."id"

table Tags {
  id serial [pk]
  name varcharacter [255, not null]
}

table JoinAlbumsTags {
  id serial [pk]
  albumId integer [not null]
  tagId integer [not null]
}

Ref: "Albums"."id" < "JoinAlbumsTags"."albumId"
Ref: "Tags"."id" < "JoinAlbumsTags"."tagId"

```
