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

This performs Last.fm's authentication flow and prints the `session_key`, which you will need to paste back into `config.py` before the main application is run.

# LibreFM

# ListenBrainz

# Telegram