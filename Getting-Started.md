# Requirements

As a python application, Matchbox is pretty flexible in terms of where you want to run it. My personal setup uses a Raspberry Pi Model 3B with a USB audio card for the input.

High-level requirements are:
-   Python 3
-   Working microphone or audio input device
-   Internet access for provider APIs

Python dependencies:

-   requests
-   pyaudio
-   pylast
-   pylistenbrainz

------------------------------------------------------------------------

# Installation

Clone the repository and install dependencies:

``` bash
git clone https://github.com/hcuk94/matchbox.git
cd matchbox

python -m venv .venv
source .venv/bin/activate

pip install -r requirements.txt
```

NB: On Mac devices a manual install of PortAudio is required, this can be done via Homebew with
``brew install portaudio``

Copy the sample config:

``` bash
cp config_sample.py config.py
```

Edit `config.py` with your provider credentials.

For Last.fm, set `api_key` and `api_secret`, then run:

``` bash
python3 lastfm_oauth.py
```

This performs Last.fm's desktop authorization flow and prints the `session_key`
to paste back into `config.py`.

Start MatchBox with:

``` bash
python main.py
```
Consider running as a service to avoid the need to manually start/monitor the application.

------------------------------------------------------------------------

# Usage

1.  Configure at least one **match provider**
2.  Configure at least one **notify provider**
3.  Start the application
4.  Play music that your microphone/input can hear

Logs will indicate:

-   recording start
-   silence detection
-   provider lookup
-   track match
-   notification activity
