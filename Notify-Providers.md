# LastFM

Last.fm is the provider for which MatchBox was originally designed, and by enabling it your matched tracks will be scrobbled to your Last.fm listening history.

To set up Last.fm, you will first need to register an API Account for your instance of the MatchBox application. This can be done at the following link: https://www.last.fm/api/account/create

Sign up with your email address and give a name and description to the app - you don't need real values for the URL fields so something like the below would be suitable:
- Name: MatchBox
- Description: Scrobbler for offline music
- Callback URL: http://localhost
- Application Homepage: http://localhost

Once your API Account registration is complete, Last.fm will provide you with an API Key and API Secret. You should paste these values into the `api_key` and `api_secret` for Last.fm in your `config.py` file, then run:

``` bash
python3 lastfm_oauth.py
```

This performs Last.fm's authentication flow and prints the `session_key`, which you will need to paste back into `config.py` before the main MatchBox application is run.


# LibreFM (GNU FM)

LibreFM (GNU FM) is an open source and independent equivalent to Last.fm, which uses the same protocols so it can be used as a direct swap-in service.

It does not support the same modern authentication (OAuth) flow as Last.fm, so you will need to store your LibreFM username and password directly in the config file. 

The `api_key` and `api_secret` fields exist in LibreFM only for parity with the Last.fm API, and in reality can be set to any 32-character string. You can leave these at the default value of: `abcdef1234567890abcdef1234567890`

# ListenBrainz

ListenBrainz is a service from MusicBrainz which provides similar functionality to Last.fm and Libre.fm, but with its own architecture.

Integrating with ListenBrainz is simple and requires just your User Token, which you can find on the ListenBrainz website under your [user settings](https://listenbrainz.org/settings/).

Simply paste your user token into the ListenBrainz section of your config.py (and set enabled to True).

# Telegram