## Codex Adapter for CodeCompanion

This adapter connects CodeCompanion to OpenAI's Codex backend — the same API
used by the official [Codex CLI](https://github.com/openai/codex) — via your
**ChatGPT Plus/Pro subscription**. No OpenAI API key or separate billing is
required.

## File Structure

```text
lua/codecompanion/adapters/http/codex/
├── init.lua       (Adapter definition)
├── auth.lua       (OAuth2 + PKCE manager)
└── constants.lua  (Shared configuration)
```

## Installation

Using [lazy.nvim](https://github.com/folke/lazy.nvim):

```lua
{
  "olimorris/codecompanion.nvim",
  dependencies = {
    -- ... other dependencies ...
    "viespejo/cc-adapter-codex.nvim",
  },
}
```

## Configuration

```lua
require("codecompanion").setup({
  adapters = {
    codex = function()
      return require("codecompanion.adapters").extend("codex", {})
    end,
  },
  interactions = {
    chat = { adapter = "codex" },
  },
})
```

### Multi-Account Support (Profiles)

Each profile maintains its own separate token file, allowing you to switch
between multiple ChatGPT accounts:

```lua
require("codecompanion").setup({
  adapters = {
    codex_personal = function()
      return require("codecompanion.adapters").extend("codex", {
        opts = { profile = "personal" },
      })
    end,
    codex_work = function()
      return require("codecompanion.adapters").extend("codex", {
        opts = { profile = "work" },
      })
    end,
  },
  interactions = {
    chat   = { adapter = "codex_personal" },
    inline = { adapter = "codex_work" },
  },
})
```

## Authentication Flow

Authentication uses the **same official OAuth2 + PKCE flow** as the Codex CLI
(`auth.openai.com`). Two token types are managed automatically:

1. **Refresh Token (Persistent)**: Long-lived token stored on disk.
   - **Initial setup**: Triggered automatically when no token file exists for
     the current profile.
   - **Manual**: Force re-authentication at any time with
     `:CodeCompanionCodexAuth [profile]`.
   - **Process**: Opens your browser to `auth.openai.com`. A temporary local
     server on `localhost:1455` captures the authorization code automatically.

2. **Access Token (Ephemeral)**: Short-lived bearer token sent in every request.
   - **Automatic**: Refreshed transparently before each API call using the
     Refresh Token.
   - **Memory Cache**: Cached in memory and only renewed ~2 minutes before
     expiry, minimizing network overhead.

> **Note:** Port `1455` must be reachable on loopback (`127.0.0.1`). This is
> the redirect URI registered with OpenAI's OAuth client and cannot be changed.

## Models

| Model | Formatted Name | Reasoning | xhigh effort |
|---|---|---|---|
| `gpt-5.4` | GPT 5.4 | ✅ | ✅ |
| `gpt-5.3-codex` | GPT 5.3 Codex | ✅ | ✅ |
| `gpt-5.2` | GPT 5.2 | ✅ | ✅ |
| `gpt-5.2-codex` | GPT 5.2 Codex | ✅ | ✅ |
| `gpt-5.1-codex-max` | GPT 5.1 Codex Max | ✅ | ✅ |
| `gpt-5.1-codex` | GPT 5.1 Codex | ✅ | — |
| `gpt-5.1-codex-mini` | GPT 5.1 Codex Mini | ✅ (medium+) | — |
| `gpt-5.1` | GPT 5.1 | ✅ | — |

Default model: `gpt-5.1-codex`

## Schema Parameters

| Parameter | Default | Description |
|---|---|---|
| `model` | `gpt-5.1-codex` | Model to use |
| `reasoning_effort` | `medium` | Effort level for reasoning models (`none`/`low`/`medium`/`high`/`xhigh` depending on model) |
| `reasoning_summary` | `auto` | Reasoning summary verbosity (`auto`/`concise`/`detailed`) |
| `text_verbosity` | `medium` | Output verbosity (`low`/`medium`/`high`) |

## Key Features

- **No API key required**: Uses your ChatGPT Plus/Pro subscription via OAuth.
- **PKCE security**: Authorization code flow with PKCE — no client secret
  stored locally.
- **Reasoning/Thinking**: Full support for reasoning models with configurable
  effort levels and reasoning summaries per-model.
- **Encrypted reasoning continuity**: `reasoning.encrypted_content` is
  preserved across turns for stateless multi-turn reasoning.
- **Tools**: Compatible with CodeCompanion's Agents and Tools ecosystem.
- **Token tracking**: Displays input/output/total token usage per response.
- **Multi-Profile**: Multiple ChatGPT accounts via `opts.profile`.

## Requirements

- A **ChatGPT Plus or Pro** subscription.
- `curl` installed on your system.
- `openssl` installed (used for PKCE code challenge generation).
- Port `1455` available on loopback during authentication.
- CodeCompanion v18.0.0 or later.

## Troubleshooting

- **Port conflict**: If port `1455` is in use, close the conflicting process
  and run `:CodeCompanionCodexAuth` again.
- **Browser doesn't open**: Copy the URL printed to `:messages` and open it
  manually in your browser.
- **Token expired / 401 errors**: Run `:CodeCompanionCodexAuth` to
  re-authenticate.
- **`store must be set to false` error**: Ensure you are running the latest
  version of the adapter. This error indicates the request body was not
  assembled correctly.
- **Logs**: Use `:CodeCompanionLog` to view detailed request/response data.
- **Token location**: Tokens are stored in `stdpath("data")` as
  `codex_oauth_token[_profile].json`.

## ⚠️ Usage Notice

This adapter uses OpenAI's official OAuth authentication flow (the same method
used by OpenAI's official Codex CLI). It is intended for **personal development
use** with your own ChatGPT Plus/Pro subscription.

Not intended for commercial resale, multi-user services, or any use that
violates [OpenAI's Terms of Service](https://openai.com/policies/terms-of-use/).
For production applications, use the
[OpenAI Platform API](https://platform.openai.com/).

## 🙏 Acknowledgements

- [Oli Morris](https://github.com/olimorris) for creating
  [CodeCompanion.nvim](https://codecompanion.olimorris.dev)
- [numman-ali](https://github.com/numman-ali) for
  [opencode-openai-codex-auth](https://github.com/numman-ali/opencode-openai-codex-auth),
  which documented the OAuth flow and Codex backend API used by this adapter
