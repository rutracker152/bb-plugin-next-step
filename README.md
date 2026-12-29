# Next Step for BB

[На русском](README.ru.md) · [BB marketplace](https://getbb.app/marketplace/next-step) · [Евгений Смирнов](https://github.com/rutracker152)

After a Codex reply, Next Step can suggest one follow-up in the empty message box. For example, after discussing questions for a client, you can turn “Draft a 30-minute agenda” into a more specific request before sending it.

![A suggested meeting agenda request in the BB composer, with the Tab key hint](screenshots/suggestion.png)

**Tab** or a tap inserts the suggestion as a draft. **Esc** in the editor dismisses it for this reply in the current tab. Typing hides it. You decide whether to send it. A missing suggestion can simply mean Codex found no useful next step.

## Install and enable

1. Use BB 0.49+ with the built-in composer and a compatible Plugin SDK (0.6.132+). On the machine running the thread, install Codex CLI and sign in. Check with `codex --version` and `codex login status`.
2. Install **Next Step** from the BB catalog. For a specific release use `bb plugin install "git:https://github.com/rutracker152/bb-plugin-next-step.git@v0.2.0"` instead. BB needs Git for this source. If BB reports a duplicate ID, check Installed plugins for a local copy first.
3. In **Settings → Next Step**, turn on **Suggest follow-ups**. In 0.2.0 the default changed to **off**. Check the switch after upgrading. A saved preference can override the default.
4. Open a completed Codex thread with an empty draft. Suggestions follow the language of your latest message. The insert action uses Russian in a Russian BB interface and English otherwise.

![Next Step settings with suggestions enabled](screenshots/settings.png)

## Cost and privacy

When enabled, opening or returning to a completed thread can start an extra `codex exec` request. It uses CLI credentials on that host and can consume quota or incur charges. The plugin does not require its own API key. Keep it off for conversations that must not be sent to that CLI.

- The request includes up to 1,800 characters from each of the last three user messages and 6,500 from the latest reply. It skips agent-only input parts and attachment files. Text can still contain sensitive information.
- The plugin uses a separate temporary directory, read-only sandbox and ephemeral session. It requests no shell, web search or subagents. It sets a 35-second generation timeout and removes temporary files on completion.
- BB stores the most recent suggestion or null, a cache key and a timestamp per thread. The result can be reused for 24 hours. This is a reuse limit, not a deletion deadline. The plugin replaces the entry on regeneration and clears it on a thread deletion event.

## Check or disable

```sh
bb next-step status --json
bb plugin config next-step set enabled false
bb plugin logs next-step -n 20
```

Set `enabled true` to enable. `bb next-step suggest --thread THREAD_ID --json` can use quota and never sends a message. Check the thread host, Codex login and the built-in composer if suggestions stop appearing. Custom composers may lack the DOM markers this plugin uses.

## Development

Use Node.js 22, npm, `bb` and `bb-app`. See [verification notes](RELEASE_CHECK.md).

```sh
npm ci --include=dev
npm run typecheck
npm test
npm run build
npm run check:clean
```

[MIT](LICENSE) · [Report a problem](https://github.com/rutracker152/bb-plugin-next-step/issues)
