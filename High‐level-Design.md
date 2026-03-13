The simple principle of MatchBox is to monitor an audio source for music playback, use a 3rd party API to identify (match) the track played, and inform appropriate downstream services (notify).

You can therefore think of MatchBox as a simple Service Bus - the input is regular samples from an audio channel, the translation is a match to a known musical work, and the output is metadata associated with the musical work.

At startup, MatchBox imports provider classes dynamically from configured package directories for 2 different types of provider:
- A 'match' provider is a service which receives recorded audio and attempts to match it to a known musical work.
- A 'notify' provider will receive notification of each matched work.

Note that the two different provider types function in slightly different ways:
- Match providers are crucial to the core functionality of the application. Providers enabled in config are tried sequentially, in user-defined priority order, until either a successful match is found or all providers are exhausted. The combination of priority values and the `retrigger_time` config option are key to striking a successful balance of matching accuracy vs. cost.
- Notify providers are to be configured based entirely on user preference and simply act as a means of passing on the data from the match provider. All enabled notify providers will be notified by MatchBox after a successful match.

Each application cycle performs:

1.  Record audio sample
2.  Detect silence
3.  Attempt track match using match providers (priority order, until match is found or all providers exhausted)
4.  If successful, notify downstream services (all which are enabled in config)
5.  Sleep for configured interval
6.  Repeat

Process:

    Audio Input → Recorder → Silence Detection → Match Provider → Track Result → Notify Providers

<img width="497" height="557" alt="matchbox-flow" src="https://github.com/user-attachments/assets/621a300b-c9e9-4560-837f-8a1e837bcf83" />
