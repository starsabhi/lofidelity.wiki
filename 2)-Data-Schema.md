![Screen Shot 2022-05-26 at 3 31 09 PM](https://user-images.githubusercontent.com/8154112/170590237-53c1e95e-7e96-4f0b-95cd-3c96a9df6f70.png)


https://dbdiagram.io/d/628fbb3df040f104c1a3f9e8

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
