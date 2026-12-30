# ViceVox for Hermes Agent

[ViceVox](https://vicevox.com) gives Hermes your own social media accounts: it posts, replies to
comments and DMs, likes and follows on 43 platforms. This package holds only configuration: the address
of the hosted MCP server and the `vicevox` skill. It runs no code on your computer.

```sh
hermes plugins install vicevox/agent-plugin/hermes
hermes mcp add vicevox --url https://mcp.vicevox.com/mcp --auth oauth
```

The second command signs in. ViceVox opens in your browser and you select Allow. Then ask: "Who am I in
ViceVox, and which accounts can I use?"

The package marks the server as untrusted, so Hermes asks you before each tool call that can write. When
you add the server by hand as above, put `trust: untrusted` in its entry in `~/.hermes/config.yaml` too.

Each tool call and its arguments go to mcp.vicevox.com, which acts on the social accounts you connected.
Post, reply and message tools are public or reach other people. ViceVox is a paid service with a 7-day
trial, USD 29 to 399 a month. A sandbox account needs no plan.

[Documentation](https://vicevox.com/docs/mcp), [privacy](https://vicevox.com/legal/privacy),
contact@vicevox.com
