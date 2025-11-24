# User story
As a user I want to connect several galleries together so I can combine several gallery as sources from public or private hosts to a larger gallery

# Acceptance criteria
* Remote galleries are defined in the `gallery.config.yml`
* The server combines the databases of local and remote galleries to one database
* API `/api/database.json` is kept
* API `/api/database/tree/:id` is kept.
