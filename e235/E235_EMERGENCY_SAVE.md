# E235 emergency save

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

- Frozen preregistration and fresh salts: `E235_PREREGISTRATION.json`, `E235_PREREGISTRATION_FREEZE.json`.
- Code: `cain/cain2027/e235/` (`engine.py`, `hosted.py`, `run.py`, `verify_e235_offline.py`).
- Build: `scripts/evolution235/build_e235.py`.
- Status: `E235_STATUS.json` = `INTERRUPTED_BATTERY_EMERGENCY`.
- The run process was still active at the time of saving and had not written a result report.
- **No E235 result is claimed and E235 is not published.**
- Git: `65e1b4c61` (emergency status/log), `2b09daa88` (code/prereg checkpoint).
- External backup: `/root/e235_emergency_backup.tar.gz`.
- Resume: `nohup python3 -u -m cain.cain2027.e235.run > /tmp/e235_run.log 2>&1 &`, then build/verify/tamper/seal only if the verifier passes.
- E232 (162), E233 (163), E234 (165) remain sealed, committed and live on all surfaces.
