# RAUFZEN BR Glory Panel (White Label)

White-label build of a BR Rank Glory web/control panel.

## Setup

```bash
pip install -r requirements.txt
# set your own admin password
export ADMIN_PASSWORD="change-me"
python3 app.py
```

Panel runs on `http://0.0.0.0:20000` by default.

## Notes
- Default admin password is `admin123` if `ADMIN_PASSWORD` is not set. Change it.
- Local state files (`accounts.json`, `token_cache.json`, `devices.json`, etc.) are ignored by git.
- Use responsibly and only on accounts/systems you own.
