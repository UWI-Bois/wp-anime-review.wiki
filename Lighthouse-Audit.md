Following a Google Developer Tools Web Application Audit, the results of which are shown below:

1. Performance: 65%
2. Accessibility: 66%
3. Best Practices: 71%
4. SEO: 85%
5. Progressive Web App: Not Applicable

# Performance
The website overall took too long to load, an average of 4 seconds until the first meaningful render.

# Accessibility
In general, there are a handful of accessibility attributes like `alt` and `aria-*` which are not implemented effectively or consistently.

# Best Practices
These mainly deal with the fact that the site does not use HTTPS, but is a result of Free Web Hosting. There also exists vulnerable front end JavaScript libraries: `jQuery@1.12.4(2)` medium.

# SEO
Almost all of the audits for this section are passed, except for two (2) metadata fails on the `Document` and `image` DOM entities.