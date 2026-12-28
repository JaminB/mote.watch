# mote.watch

Publishes [Mote](https://github.com/JaminB/mote) at mote.watch. There is no code of Mote here: issues and pull requests belong in [JaminB/mote](https://github.com/JaminB/mote).

A workflow looks every 20 minutes for the newest commit on Mote's `main` that passed its CI, builds it, and publishes it. `commit.txt` on the site names that commit. To publish at once, run the workflow by hand.
