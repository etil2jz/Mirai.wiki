Welcome to the Mirai wiki!

## Configuration Guide
```yml
# This is the main configuration file for options provided by Mirai.

verbose: false
logger:
  # Remove useless logging messages in console. Default is true.
  suppress-init-legacy-material-errors: true
  suppress-ignored-advancement-warnings: true
  suppress-unrecognized-recipe-errors: true
checks:
  # Should we use the vanilla anticheat to
  # check flight and vehicle flight? Default is true.
  flight: true
  vehicle-flight: true
# Should we log the players' coordinates in console? Default is true.
log-player-login-location: true
# How many bees should a hive contain? It may help
# reducing hive ticking. Default respects vanilla (3).
max-bees-in-hive: 3
sign:
  # Should a player with the 'purpur.sign.edit' permission
  # be able to edit a sign by right clicking? Default is false.
  right-click-edit: false
  # Should a player with the 'purpur.sign.color' permission
  # be able to use colors on signs? Default is false.
  allow-colors: false
# Should entities use Nether and End portals? Even if false doesn't respect vanilla,
# it could help with entity lag machines or potential dupes. Default is true.
entities-can-use-portals: true
# Should we perform an entire entity speed check even for obvious
# returns or skip them and set the correct value directly? Default is true.
fast-speed-check: true
# Should we tick expensive datapack checks or skip them?
# Safely disable them if you DON'T use datapacks. Default is true.
criterion-trigger:
  enter-block: true
  tick: true
  # This one is tricky. Location, if disabled, won't give you any
  # advancement related to structures (Strongholds for example).
  location: true
# Should we run the metrics service at server start? Default is false.
enable-server-metrics: false
# Should we use a different 'Math.round' function that provides an equivalent result faster
# by ~1.27x. It may change some behaviors requiring exact results. Default is false.
use-risky-mathround-opt: false
# Should we fix a bug stucking players in portals? Default is true.
player-fix-stuck-in-portal: true
# Should we use a more reliable keepalive function for players with a poor
# connection? It may help them to timeout less often. Default is true.
use-alternate-keepalive: true
# Should we skip sending useless entity packets to players? It reduces
# bandwidth, pps, and helps players with a poor connection. Default is true.
dont-send-useless-entity-packets: true
config-version: 1
```