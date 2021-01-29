# About Profiles

Profiles dictate how incoming video files get processed. They control how streams get chosen, how they get encoded, and how the final file gets named.

When the application is started with an empty config folder, it will write out a `config.json` file with a default profile populated. The current default config can be seen [here](https://github.com/whichken/horadrictube/blob/main/src/config.default.json).

## Multiple Profiles

As seen in the `config.json` file, there is a top-level key called `profiles`. This object is an associative array that allows you to have multiple profiles keyed by names. There must be a `default` profile.

## Profile Schema

A profile is made up of four main sections:

### `pathMappings`

Default: `"pathMappings": [{ "from": "/media/", "to": "/" }]`

This array controls how paths from incoming webhooks get rewritten to point to actual files. This is needed in case the applications sending events have their docker mounts set up differently than horadric tube's mounts.

For example, consider a file that lives in your actual filesystem with a path of `/mnt/user/media/Television/Some Show/Episode S01E01 - HDTV-720p.mkv`. Imagine that Sonarr has the volume mount of `-v /mnt/user/media/Television:/media` and that horadric tube has a mount of `-v /mnt/user/media:/data`. Sonarr would send an event that has a path of `/media/Some Show/Episode S01E01 - HDTV-720p.mkv`, while horadric would expect it at `/data/Television/Some Show/Episode S01E01 - HDTV-720p.mkv`. To correct this, add the following element to the `pathMappings` array: `{"from": "/media/", "to": "/Television/"}`. The application will automatically append the `/data/` prefix.

The app will loop over the array in order and rewrite the path if it applies. The incoming path must **begin** with the `from` value, it won't rewrite the middle of paths.


### `fileRenames`

This array will control how the output filename will differ from the original, if desired.