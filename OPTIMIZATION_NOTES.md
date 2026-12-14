# Optimization notes

This archive preserves the original project and changes only `shared_client.py` and
`plugins/batch.py`.

## Changes
- Set Pyrofork `Client.DOWNLOAD_PARTS_IN_FLIGHT = 8` before client instances are created.
  Pyrofork documents the default as 4; 8 is an experimental setting. If you see
  `FloodWait`, connection errors, or unstable downloads, change it back to 4.
- Cache dialog-list initialization per client so `/single` and `/batch` do not
  enumerate dialogs before every private-channel message. The existing forced
  refresh fallback remains if message lookup fails.
- Start the download speed timer immediately before `download_media()` and use
  `time.monotonic()` so the displayed download rate excludes setup time and is
  not affected by wall-clock changes.
- Reduce the fixed 10-second pause between batch items to 1 second. This improves
  total batch completion time; it does not increase the speed of an individual file.

## Important
- These changes optimize the client-side request pipeline but cannot guarantee a
  specific throughput. Telegram DC routing, account limits, Koyeb network/CPU,
  and file CDN routing still affect real download speed.
- Test `/single` with the same file before and after deployment. Then test a small
  `/batch`. If FloodWait/network errors occur, set `DOWNLOAD_PARTS_IN_FLIGHT` to 4.
- No `.env`, bot token, API hash, or session string is included.
