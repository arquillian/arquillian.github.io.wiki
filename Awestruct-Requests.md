This page documents the change we would like to see in Awestruct.

* Don't require empty front matter (two consecutive --- lines) in content (layout could be provided by extension)
* /page/2 instead of /page2 for pagination pages
* Support grabbing vendor/assets from gem (like Rails asset pipeline: http://guides.rubyonrails.org/asset_pipeline.html)
* Support loading assets from CDN in production, but from local in development
* blog index & home page does not refresh after writing new blog entry (need to touch files)
* don't try to generate page ending in ~ (solved by changing vim backupdir or adding the line *~ to .awestruct_ignore)

