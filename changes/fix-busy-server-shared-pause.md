### Fixed

- **A stream's last pieces no longer crawl at 99 %**: when a piece server answers 429 or 503, all of a stream's connections wait out the pause together and then go on in parallel, instead of closing one by one and leaving a single connection to fetch the last pieces. A busy moment counts as one pause however many connections the server turned away in it, so a pause does not end the download early.
