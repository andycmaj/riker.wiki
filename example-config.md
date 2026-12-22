```
```
 cat ~/.riker/config.json
{
  "repos": {
    "andycmaj/riker": "<path to riker clone dir>",
  },
  "brain": {
    "triageModel": "haiku",
    "agentModel": "sonnet",
    "assistantModel": "sonnet",
    "assistantSimpleModel": "haiku",
    "slackModel": "haiku"
  },
  "maxActiveAgents": 4,
  "spend": {
    "capEnabled": true,
    "dailyUsd": 25
  },
  "chat": {
    "idleMinutes": 55,
    "homeMaxTokens": 60000
  },
  "inbox": {
    "expireDays": 14
  },
  "worktreeCommand": "wt -C {repo_path} switch {create} {branch} --no-cd --format json -y",
  "autostart": true,
  "learning": true,
  "triage": {
    "noise": [
      {
        "author": "\\[bot\\]$|^dependabot|^github-actions",
        "reason": "a bot wrote it"
      },
      {
        "githubReason": ["ci_activity"],
        "reason": "CI activity"
      },
      {
        "githubReason": ["state_change", "subscribed"],
        "reason": "a state change on a thread you only follow"
      }
    ],
    "escalate": {
      "github": ["assign", "mention", "review_requested"],
      "slack": ["dm", "mention"]
    },
    "reviewTeams": [],
    "ignoreTeams": []
  },
  "theme": "default",
  "log": {
    "enabled": true,
    "level": "trace"
  },
  "capabilities": {
    "grants": {
      "general": ["slack.read", "docs.read", "docs.write", "notion.read"],
      "assistant": ["slack.read", "docs.read", "notion.read"],
      "manager": [
        "slack.read",
        "docs.read",
        "docs.write",
        "notion.read",
        "notion.write"
      ]
    }
  },
  "journal": {
    "enabled": true
  },
  "story": {
    "enabled": true
  },
  "digests": {
    "watcherModel": "haiku"
  },
  "slack": {
    "enabled": true,
    "transport": "token",
    "pollSeconds": 60,
    "channels": ["<CHANNEL TO WATCH>"]
  },
  "remote": {
    "enabled": true,
    "pollSeconds": 15,
    "notify": [],
    "channel": "<CHANNEL ID THAT YOU CAN TALK TO RIKER THROUGH>"
  },
  "actions": {
    "summarize": {
      "model": "haiku"
    }
  },
  "github": {
    "enabled": true,
    "pollSeconds": 120,
    "mergeMethod": "squash",
    "watch": ["andycmaj/riker"]
  },
  "keys": {
    "terminal": { "ctrl+z": "riker" }
  }
}
```