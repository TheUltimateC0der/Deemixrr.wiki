# How to host your own deemixrr instance
Since deemixrr uses docker for deployment, it is pretty easy to spin up your own instance.

1. You need a config file for deemix

`config.json` file must be placed in the directory that gets mounted for the deemix settings.

If you already used deemix on the machine where you want to install deemixrr, you can also just mount that config dir. This should be `~/.config/deemix` on your host.

```json
{
  "downloadLocation": "/mnt/unionfs/Media/Audio",
  "tracknameTemplate": "%tracknumber% - %title%",
  "albumTracknameTemplate": "%tracknumber% - %title%",
  "playlistTracknameTemplate": "%position% - %artist% - %title%",
  "createPlaylistFolder": true,
  "playlistNameTemplate": "%playlist%",
  "createArtistFolder": true,
  "artistNameTemplate": "%artist%",
  "createAlbumFolder": true,
  "albumNameTemplate": "%album%",
  "createCDFolder": false,
  "createStructurePlaylist": false,
  "createSingleFolder": true,
  "padTracks": true,
  "paddingSize": "0",
  "illegalCharacterReplacer": "_",
  "queueConcurrency": 22,
  "maxBitrate": "9",
  "fallbackBitrate": true,
  "fallbackSearch": false,
  "logErrors": false,
  "logSearched": false,
  "createM3U8File": true,
  "syncedLyrics": true,
  "embeddedArtworkSize": 1400,
  "localArtworkSize": 1400,
  "saveArtwork": true,
  "coverImageTemplate": "cover",
  "saveArtworkArtist": true,
  "artistImageTemplate": "folder",
  "PNGcovers": true,
  "jpegImageQuality": 100,
  "dateFormat": "M-D-Y",
  "removeAlbumVersion": false,
  "featuredToTitle": "0",
  "titleCasing": "nothing",
  "artistCasing": "nothing",
  "executeCommand": "",
  "tags": {
    "title": true,
    "artist": true,
    "album": true,
    "cover": true,
    "trackNumber": true,
    "trackTotal": true,
    "discNumber": true,
    "discTotal": true,
    "albumArtist": true,
    "genre": true,
    "year": true,
    "date": true,
    "explicit": true,
    "isrc": true,
    "length": true,
    "barcode": true,
    "bpm": true,
    "replayGain": true,
    "label": true,
    "lyrics": true,
    "copyright": true,
    "composer": true,
    "involvedPeople": true,
    "savePlaylistAsCompilation": false,
    "useNullSeparator": false,
    "saveID3v1": true,
    "multitagSeparator": "andFeat",
    "multiArtistSeparator": "default",
    "singleAlbumArtist": false
  },
  "saveDownloadQueue": false,
  "overwriteFile": "n",
  "playlistFilenameTemplate": "playlist",
  "localArtworkFormat": "jpg",
  "albumVariousArtists": true,
  "removeDuplicateArtists": false,
  "embeddedArtworkPNG": false
}
```

2. Create the `docker-compose.yaml`

* Do yourself a favor, and change the passwords ...
* `JobConfiguration__GetUpdatesRecurringJob=15 * * * *` cron expression. Defines how often updates get fetched from the deezer api. https://crontab.guru/
* `PGID` group id of your user
* `PUID` user id of your user
* `/opt/deemixrr/deemix:/config/.config/deemix` mount deemix settings
* `/mnt/unionfs:/mnt/unionfs` mount your media dir. Remind this, when creating your folder in deemixrr

```yaml
version: '3'
services:
    deemixrr:
        image: theultimatecoder/deemixrr:latest
        environment:
            # Connectionstring for the database
            - ConnectionStrings__DefaultConnection=server=mssql;uid=sa;pwd=H^yi4HtSY$rgd@ptd9PD6YN#dJni6HsNnG^kouXB62zcd4jQKAyw3hp3HcCA7Zp2qco6R&!oC%YzCV#!B5r@tWZerb6KB3NywiCzbeVy#Z6m#q6$Dq4WgFb2!o%vLV^T;database=Deemixrr;pooling=true
            # Hangfire dashboard
            - Hangfire__DashboardPath=/autoloaderjobs
            - Hangfire__Password=p2S3cVY6Yojkby9PYG3AbGPqVzbo8KLS
            - Hangfire__Username=Deemixrr
            - Hangfire__Workers=2
            # Configure the cron expression for your job
            - JobConfiguration__GetUpdatesRecurringJob=15 * * * *
            - JobConfiguration__SizeCalculatorRecurringJob=* 6 * * *
            - Kestrel__EndPoints__Http__Url=http://0.0.0.0:5555
            # Use the id command in your shell to determine the ids
            - PGID=1234
            - PUID=1234
        ports:
            #remove this if you use something like nginx reverse-proxy
            - 5555:5555
        depends_on:
            - mssql
        volumes:
            # Mount the deemix config files
            - /opt/deemixrr/deemix:/config/.config/deemix
            # Mount your media folder
            - /mnt/unionfs:/mnt/unionfs
    mssql:
        image: microsoft/mssql-server-linux:latest
        environment:
            - SA_PASSWORD=H^yi4HtSY$rgd@ptd9PD6YN#dJni6HsNnG^kouXB62zcd4jQKAyw3hp3HcCA7Zp2qco6R&!oC%YzCV#!B5r@tWZerb6KB3NywiCzbeVy#Z6m#q6$Dq4WgFb2!o%vLV^T
            - ACCEPT_EULA=Y
        volumes:
            # Persist the db files
            - /opt/deemixrr/mssql:/var/opt/mssql
```


3. Open your browser, and enter the address where your deemixrr instance lives
* You will be redirected to the registration page.
* Enter an email and password you want to use
* penetrate the Submit button
* The registration is now locked, no users can register.
* Sign In
* Create a new folder
* Add your artists and/or playlists

4. Donate

I would appreciate your donation. Just a single $ makes a difference. You can donate here: https://github.com/sponsors/TheUltimateC0der
