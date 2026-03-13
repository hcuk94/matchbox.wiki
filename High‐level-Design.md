At startup, MatchBox imports provider classes dynamically from
configured package directories:
- A 'match' provider is a service which receives recorded audio and attempts to match it to a known musical work.
- A 'notify' provider will receive notification of each matched work.

Each cycle performs:

1.  Record audio sample
2.  Detect silence
3.  Attempt track match using match providers (priority order, until match is found or all providers exhausted)
4.  If successful, notify downstream services (all which are enabled in config)
5.  Sleep for configured interval
6.  Repeat

Process:

    Audio Input → Recorder → Silence Detection → Match Provider → Track Result → Notify Providers

<img width="497" height="557" alt="matchbox-flow" src="https://github.com/user-attachments/assets/621a300b-c9e9-4560-837f-8a1e837bcf83" />
