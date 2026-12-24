## Plugins for Claude Code and Codex

dforge and dagents take a larger piece of work from your request to a reviewed result. You approve what
is to be built before the code is written. Two smaller plugins teach coding agents to use two UI
libraries.

| Plugin | What it does |
| --- | --- |
| [**dforge**](https://github.com/drai-plugins/dforge) | Plans work with you, builds it in short sessions, and reports what was checked and what was not. |
| [**dagents**](https://github.com/drai-plugins/dagents) | Splits planned work into scored tasks, each built by one agent and reviewed by another. |
| [**darkraise-ui**](https://github.com/drai-plugins/marketplace/tree/main/plugins/darkraise-ui) | Teaches coding agents to write React code with the `darkraise-ui` package. |
| [**darkraise-win32ui**](https://github.com/drai-plugins/marketplace/tree/main/plugins/darkraise-win32ui) | Teaches coding agents to write Windows desktop code with the `Darkraise.Win32UI` package. |

<p align="center">
  <a href="https://github.com/drai-plugins/dforge"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/dforge-dark.png">
    <img src="images/dforge-light.png" width="720" alt="dforge in Claude Code's terminal: on the left the agent writes a test and code, on the right the cockpit shows a plan with two of four phases built and an auto run.">
  </picture></a>
  <br>
  <sub>dforge in an auto run. The real program; the project, the account and the answers are made up.</sub>
</p>

All of them install from [one marketplace](https://github.com/drai-plugins/marketplace). In Claude
Code:

```text
/plugin marketplace add drai-plugins/marketplace
/plugin install dforge@drai-plugins
```

For Codex, see the [marketplace's page](https://github.com/drai-plugins/marketplace#codex).
