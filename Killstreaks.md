Plugin provides you ability to count players killstraks in file killstreak.yml and send messages in chat using hex color.

There is 2 section that handles the killstreaks:
```
killstreak:
  enable: true
  send_killstreakMessage_every_time_player_kills_a_victim: false
  messages: true
```
And

```
messages:
  killstreak:
    5: "Player %killer% is on rampage with streak of: %killstreak%"
    10: "HOLLY COW, %killer% is DOMINATING with streak of: %killstreak%"
    15: "SOMEBODY STOP %killer% WITH A KILLSTREAK OF: %killstreak%"
```
<br />
In killstreak section you may set `enable` true or false <br />
if true will count players killstreak and write to file killstreak.yml <br />
if false killstreaks are complitely disabled<br />

`send_killstreakMessage_every_time_player_kills_a_victim`
this section is true or false
if true killstreak messages will be sent everytime if player has killstreak.
for example 
```
Player MrDarkiMC is on rampage with streak of: 6
Player MrDarkiMC is on rampage with streak of: 7
Player MrDarkiMC is on rampage with streak of: 8
Player MrDarkiMC is on rampage with streak of: 9
HOLLY COW, MrDarkiMC is DOMINATING with streak of: 10
```
if false messages will be sent only when player reached killstreak in `messages` section (see below)
for example
```
Player MrDarkiMC is on rampage with streak of: 5
HOLLY COW, MrDarkiMC is DOMINATING with streak of: 10
SOMEBODY STOP MrDarkiMC WITH A KILLSTREAK OF: 15
```
`messages` true or false - will plugin sent messages in chat
<br />

```
messages:
  killstreak:
    5: "Player %killer% is on rampage with streak of: %killstreak%"
```
5 is a number kill to activate killstreak message. It should be an number :]

