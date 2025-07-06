* GET /
* GET /health: -> status

* GET /available_models: -> dict[string]
* POST /select_model: string -> status

* POST /caption: image_file -> list[string]

* POST /index_db: folder/s3_bucket -> status
* POST /search: string -> list[image_files]
* POST /search_similar: image_file -> list[image_files]
