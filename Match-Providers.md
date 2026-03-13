# ACRCloud

ACRCloud is an ideal matching service for using MatchBox in a home setup as they offer a free tier which allows 100 matches per day.

You will need to sign up for an account at https://www.acrcloud.com and complete the required registration information.

Once registered, from the dashboard select 'Audio & Video Recognition', then choose Projects -> Audio & Video Recognition.

Click Create Project, then give it a name (e.g. MatchBox) and choose the following options:
- Audio Source: Recorded Audio
- Audio Engine: Audio Fingerprinting
- Buckets: ACRCloud Music

Click Confirm, and the page will display an Access Key, Secret Key and Host (`endpoint_domain`), which you will need to paste into the ACRCloud section of your config.py.

NB: if you are using the free tier with 100 matches per day, then consider leveraging the `retrigger_time` setting in your `config.py` - the default of 180 seconds (3 mins) is set with the average length of a song in mind, but you may prefer to adjust the frequency of your checks depending on how much music you listen to.

# AudD