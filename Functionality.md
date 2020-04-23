# Global
These elements are present on every route of the front end.

## Featured Posts
This content block is located directly under the navigation bar, visible on every front-end page. This element displays a number of the most recently published or edited Anime custom posts.

## Dynamic Banner
This content block located in the global header contains an image set by the WP Admin interface, but is overridden by any Custom Post Type's Thumbnail (Featured Image) field if applicable.

> Due to use cases, this functionality is only visible on `single-anime.php` pages.

# Front Page
The front page or index of the website has some unique content structures worth mentioning.

## Carousel
This content block is located adjacent to the *Featured Post* content block and is a carousel or slideshow of a number of random Anime custom posts. This component is paired with a *Tabbed Post* content block.

## Tabbed Posts
This component is composed of three tabs: "popular", "latest", and "trending" which show Anime custom posts and Genre custom posts sorted by certain criteria.

# Creating Custom Post Content
This creation of custom post type content is limited by certain user permissions.

## User Permissions

### Administrator
*(See default Administrator role for Wordpress)*

### Anime Author
This user can only perform CRUD operations on `Anime, Genre, and Anime Review` custom post types.

### Reviewer
This user can only perform CRUD operations on `Anime Review` custom post type.

## Custom Post Types

### Anime
1. The Title (*)
2. The Content
3. The Excerpt
4. Anime Author (*)
5. Anime Genre(s) (*)
6. Anime Release Date

### Genre
1. The Title (*)
2. The Content

### Anime Review
1. The Title (*)
2. The Content
3. Related Anime (*)
4. Review Rating (*)