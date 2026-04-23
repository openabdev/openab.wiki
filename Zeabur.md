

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
