## What's new in 1.8.1

Fixes found by a large stress test (thousands of random actions in the app, damaged files and odd numbers):

- **No more crash when you close the app** while it is still checking for or downloading an update.
- **Numbers are never guessed:** a value like "1,234" could mean 1234 or 1.234, so the app now asks you to write it clearly instead of quietly reading 1.234. This matters most for gross tonnage: "32,000" used to be saved as 32 GT.
- **CSV files saved by Excel on Windows** (with accents, or with ";" between columns) now import.
- **Automatic backups:** no extra backup when nothing changed, the newest backup is always kept even when two are made in the same second, and backups work in folders whose names contain # or %.
- Updates no longer stop if an old installer file is still open.

Not an official tool: check results with your verifier and the official EU systems.

SHA256: f94bac26a423beed6d0cdcabf6d9a98e8d6f7afb582eb000439523ea165a0c42
