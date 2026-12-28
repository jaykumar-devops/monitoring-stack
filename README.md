
## War Room: Alerts on My Phone

Prometheus checks my services, and Alertmanager sends alerts to Discord.

Flow: Prometheus -> Alertmanager -> Discord -> phone

- When the demo app was down, I got an InstanceDown alert on my phone.
- When I started the app again, I got a resolved message.
- I also fixed a false disk alert caused by a WSL system folder.
- The webhook URL is kept in a file that is ignored by Git.

I learned that a good alert must be real, clear and useful.
