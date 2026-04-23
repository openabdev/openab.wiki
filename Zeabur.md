
To customize your configuration, edit `config.toml` in the file explorer:

<img width="819" height="495" alt="image" src="https://github.com/user-attachments/assets/dc32c011-e956-4102-bf03-1c64d9221d5b" />


## Minimal Config for Zeabur 

```toml
[agent]
command = "kiro-cli"
args = ["acp", "--trust-all-tools"]
working_dir = "/home/agent"

[discord]
bot_token = "${DISCORD_BOT_TOKEN}"
allow_bot_messages = "mentions"
allow_user_messages = "multibot-mentions"

[pool]
max_sessions = 3
session_ttl_hours = 1
```

For extreme low memory instance type with 2GB memory, consider `max_sessions = 1`.
