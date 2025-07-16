***
* GET /
* GET /docs


***
* POST /caption: image_file -> list[string]

***
* POST /index: list[image_file] -> status_dict
* POST /search: string -> list[list[image_file_bytes]] (image/jpeg;base64 encoding)
* POST /search_similar: image_file -> list[list[image_file_bytes]] (image/jpeg;base64 encoding)
