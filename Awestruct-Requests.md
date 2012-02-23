This page documents the change we need in Awestruct.

* [Issue #68](https://github.com/bobmcwhirter/awestruct/issues/68) - use :no_span_caps in RedCloth (or honor config option in pipeline)
* Support for SASS version of Twitter Bootstrap (http://rubygems.org/gems/bootstrap-sass)
* Support grabbing vendor/assets from gem (like Rails asset pipeline: http://guides.rubyonrails.org/asset_pipeline.html)
* Support loading assets from CDN in production, but from local in development
* blog index & home page does not refresh after writing new blog entry (need to touch files)
* don't try to generate page ending in ~ (solved by changing vim backupdir or adding the line *~ to .awestruct_ignore)

