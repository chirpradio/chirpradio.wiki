## In attendance

Feihong, Shawn, Billy, John, Patrick

## Miscellaneous points

- Unable to get Ember app to run the import process. Last time it was run was in May?
- Traktor can handle AAC files. There's no hard requirement that all files be MP3.
- Traktor does autogain.
- Artist whitelist is not strictly necessary, especially if it becomes possible to edit more metadata in DJDB.

## Things done by the import process

- Warns about alternate spellings for artist names.
- Checks that all tracks in an album are present.
- Export metadata (title, artist, album, track number, track count) to DJDB.
- Export NML file for use by Traktor.

## Questions

- Does DJDB know about the file system locations of tracks?
- Would it make more sense to do the export of the NML file using the data in DJDB?
- Would it make more sense to do artist disambiguation using the data in DJDB?
- Where do the music files get moved to?
- Besides the previous list of items above, what else does the import process do?

## Feihong's notes

[Entry point for import process](https://github.com/chirpradio/chirpradio-machine/blob/master/chirp/library/do_periodic_import.py)

[Entry point for generating NML file](https://github.com/chirpradio/chirpradio-machine/blob/master/chirp/library/do_generate_collection_nml.py)

[Logic for generating NML file](https://github.com/chirpradio/chirpradio-machine/blob/master/chirp/library/nml_writer.py)

[Entry point for updating artist metadata in DJDB](https://github.com/chirpradio/chirpradio-machine/blob/master/chirp/library/do_push_artists_to_chirpradio.py)

[Entry point for updating album and track metadata in DJDB](https://github.com/chirpradio/chirpradio-machine/blob/master/chirp/library/do_push_to_chirpradio.py)

[It appears that DJDB knows nothing about the locations of tracks](https://github.com/chirpradio/chirpradio/blob/master/djdb/models.py#L525)