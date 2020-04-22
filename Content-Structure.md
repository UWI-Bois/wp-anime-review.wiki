# Site Map
1. Home: `/`
    1. Blog Post Index Page: `/blog`
    2. Anime Post Archive Page: `/anime`
        1. Anime Post Single Page: `/anime/%post_title%`
    3. Review Post Archive Page: `/reviews`
        1. Review Post Single Page: `/reviews/%post_title%`
    4. Genre Post Archive Page: `/genres`
        1. Genre Post Single Page: `/genres/%post_title%`
    5. Post Single Page: `/%post_title%`

# Content Types
The various customised types created for the sake of ideation.

## Genre
This custom post type was created for a similar use case as the Wordpress default `Tags` non-hierarchical taxonomy. The `Genre` is used solely to identify and categorise other content types on the website such as anime, or anime reviews.
```php
title: string, content: string
```

## Anime
This custom post type is the driving content type of the website which gives function to the other types. The anime post type is similar in function to a Wordpress default `Post/Page` post type, in that it simply is a stateless content type for displaying.
```php
title: string, content: string, anime_genres: [Genre], anime_author: str, release_date: DateTime
```

## Anime Review
This custom post type is the main functionality of the website, similar to Wordpress default `Post` post type, users are able to create reviews which have to do with an existing anime on the site.
```php
title: string, content: string, review_anime: Anime, review_rating: int
```

