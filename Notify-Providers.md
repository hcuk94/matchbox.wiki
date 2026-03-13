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

Telegram is an instant messaging app with extensive bot functionality, such that it is possible to easily configure a bot which will send your MatchBox matches in a message to a user or channel of your choosing.

You will need a Telegram Bot, which can be created by searching for @Botfather on Telegram, and following the steps to create a new bot. You will then be sent the API Key for this bot, which you can paste into the `api_key` field for Telegram in your `config.py`.

You will also need to specify which users or group chats you'd like MatchBox to message with your matched tracks:
- For an individual, message @IDBot on Telegram with `/getid` and it will respond with your ID.
- For a group chat, invite @IDBot to your Telegram group, message `/getgroupid` in the group and @IDBot will respond with your group's ID.
You can then paste the ID of your choice into the `send_to_ids` config for Telegram in your `config.py`

To message multiple users/groups on match, you can simply add more to `send_to_ids`:
```
'send_to_ids': [
    '1234567890',
    '0987654321'
],
```

You can configure the Telegram message format by editing the `message_format` field.