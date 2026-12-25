# Pund

Pund is a scripting language for MusicVoice. Commands are written with a leading `!`.

```text
!voice enable
!walk straight 5
!turn right 90
!ad 15m global Buying diamonds, dm me
!players
!pos
```

## Commands

Movement: `walk`, `turn`, `jump`, `sneak`, `sprint`, `stop`, `look`, `lookat`, `rotation`, `facing`, `follow`, `goto`, `tp`, `pos`

Chat: `say`, `cmd`, `msg`, `reply`

Ads: `ad <15m|30s|1h> <global|local> <text>`, `ad stop`, `stopad`, `ad list`

Inventory: `inv`, `count`, `equip`, `armor`, `hotbar`, `drop`, `toss`, `use`, `takeoff armor`, `clear`

Combat: `attack`, `guard`, `eat`, `autoeat`

World: `dig`, `mine`, `sleep`, `respawn`, `time`, `health`, `food`, `dimension`

Players: `players`, `nearby`, `who`, `ping`

Voice: `voice enable`, `voice disable`

Music: `music <url>`, `music stop|next|pause|play`, `volume`, `loop`, `shuffle`

Control: `wait`, `sleepms`, `echo`, `set`, `loop ... end`, `if ... endif`, `help`

Bot: `connect`, `disconnect`, `reconnect`, `stats`, `version`

## Loops and conditions

```text
!loop 3
!say tick
!turn right 45
!wait 1
!end

!if voice
!say voice is up
!endif

!set owner Steve
!say $owner is online
```

Conditions: `online`, `offline`, `voice`, `no voice`, `ads`, `no ads`.
