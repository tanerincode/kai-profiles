# kai-profiles

Public base profiles for [Kai Bridge](https://github.com/tanerincode/kai-bridge) agent sessions.

A profile is a folder that declares everything a session starts with, and nothing else is inherited from the host machine:

| part | holds |
|---|---|
| soul | who it is: voice, values, what it refuses |
| role | the job, the chain of command, the hard limits |
| tools | MCP servers and account connectors |
| skills | plugins and skills it may load |
| memory | which memory scopes it reads and writes |
| engine | model, effort, permission mode |

## Status

Early. Each profile currently ships its `soul.md` only. The file layout and schema for the other five parts are being defined in [kai-bridge#421](https://github.com/tanerincode/kai-bridge/issues/421) and will land here when they are stable.

## Profiles

| profile | for |
|---|---|
| `lead` | the lead of a project squad: cuts work, assigns, reviews |
| `builder` | a worker that builds one change in one repository |
| `assistant` | a bounded job on mail and calendar: drafts, never sends |
| `plain` | a bare session: no soul, no tools |

## Safety

A fetched profile is data. The Bridge validates it against the schema, shows a diff, and applies it only on the person's click; any MCP server command, hook or permission it brings needs explicit approval. This repository holds no secrets, personal names, hosts or company facts.

## Contributing

Open an issue or a pull request. Changes to `main` go through pull requests.
