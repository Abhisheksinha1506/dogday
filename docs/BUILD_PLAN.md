# Build plan — DogDay tribute

Evidence: README.TXT survives (point-and-click, drag'n'drop items,
right-click context menu w/ settings/save/load/record/exit, DirectX 2,
~53MB install, Asylum Productions 1996, "fully playable demo").
Mode archives ARCADE/ALLEY/HIDE + DOGINDEX.NDX. Game payload absent.

Design: one point-and-click engine, three modes matching the .DOG
archives:
- ALLEY: escape puzzle — pickups (ball, bone), hidden key under mat,
  cat distraction, locked gate exit
- HIDE: hide-and-seek vs mailman AI (patrol/chase/search states),
  20s hidden accumulation to win
- ARCADE: 60s fetch — click to throw, catch for score
Right-click context menu (save/load via localStorage), inventory
click-select + drag-drop, bottom mode tabs.
