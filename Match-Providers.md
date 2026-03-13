MatchBox currently has 2 integrations for match providers; ACRCloud and AudD. Both services are priced similarly at around $5 per 1000 requests, but ACRCloud offers a free tier which allows 100 matches per day, and is therefore a good option for starting out with MatchBox.

In either case, you may wish to consider leveraging the `retrigger_time` setting in your `config.py` to strike the right balance for your usage - the default of 180 seconds (3 mins) was chosen with the average length of a song in mind, but you may prefer to adjust the frequency of your checks depending on how often you expect different tracks to be played and what your budget or capacity for API calls is.

# ACRCloud

You will need to sign up for an account at https://www.acrcloud.com and complete the required registration information.

Once registered, from the dashboard select 'Audio & Video Recognition', then choose Projects -> Audio & Video Recognition.

Click Create Project, then give it a name (e.g. MatchBox) and choose the following options:
- Audio Source: Recorded Audio
- Audio Engine: Audio Fingerprinting
- Buckets: ACRCloud Music

Click Confirm, and the page will display an Access Key, Secret Key and Host (`endpoint_domain`), which you will need to paste into the ACRCloud section of your config.py.

# AudD

To set up AudD, you will need to go to https://audd.io and create an account. Once you have logged in simply copy your API token from the top of the dashboard page, and paste it into the `api_key` for Audd in your `config.py`. 