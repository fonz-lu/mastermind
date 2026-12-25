# Colorcode Duel

Play at https://fonz-lu.github.io/mastermind/

Create a game, send the link to a friend, and take turns cracking each other's secret colour code. No accounts needed.

`index.html` is the whole game. Moves are encrypted with a key held in the link and passed through public MQTT relays, using the bundled [MQTT.js](https://github.com/mqttjs/MQTT.js) 5.10.1 (MIT licence).

Optional phone notifications go through [ntfy.sh](https://ntfy.sh). They contain a generic message only.
