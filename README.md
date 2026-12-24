<p align="center">
  <a href="https://tracksidehq.dev">
    <img src="https://tracksidehq.dev/icon.svg" width="112" alt="Trackside icon">
  </a>
</p>

<h1 align="center">Trackside</h1>

<p align="center">
  <b>Watch your AI agents from trackside.</b><br>
  Claude Code, Codex, Gemini and local models, side by side. Your rules, your record, your Mac.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-demo-111111?style=flat-square&labelColor=000000" alt="Status: demo">
  <img src="https://img.shields.io/badge/platform-macOS%20on%20Apple%20silicon-111111?style=flat-square&labelColor=000000&logo=apple&logoColor=white" alt="Platform: macOS on Apple silicon">
</p>

<p align="center">
  <a href="https://tracksidehq.dev"><b>tracksidehq.dev</b></a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="assets/hub-chalk.webp">
    <img src="assets/hub-night-race.webp" width="900" alt="Trackside with four panes: Claude Code, Codex, Gemini CLI and a local model, each with its agent icon.">
  </picture>
</p>

---

## What it is

A desktop workbench for AI coding agents. They run with your shell, your files and your credentials; Trackside is where you watch them do it.

- **Side by side.** Real terminals in tabs and split panes, one agent in each, or one lane per session.
- **Your rules.** One policy file says what each agent may do: allow, ask or deny. Risky calls wait for you.
- **On the record.** Every call Trackside judges goes to a hash-chained trail before it takes effect.

It runs on your machine. Your code and prompts do not pass through us, and there is no telemetry.

## A look inside

<table>
  <tr>
    <td width="50%"><img src="assets/lanes-night-race.webp" alt="The lanes view: one lane per session with tool calls as dots, next to the live audit trail."><br><b>Lanes.</b> Every tool call is a dot on its session's lane.</td>
    <td width="50%"><img src="assets/edit-bench.webp" alt="Editing the workbench in place: every area and bar item can be shown or hidden."><br><b>Edit the bench.</b> Show or hide any area, bar or panel, per space.</td>
  </tr>
  <tr>
    <td><img src="assets/montar-bancada.webp" alt="The Set up workbench panel in a light theme."><br><b>Set up workbench.</b> Start from a template, save your own.</td>
    <td><img src="assets/profile-github.webp" alt="The profile window with a sample GitHub profile and recent repositories."><br><b>Profile.</b> Your usage and, if you turn it on, your GitHub through your own <code>gh</code>.</td>
  </tr>
  <tr>
    <td><img src="assets/settings-bench.webp" alt="Settings split into sections."><br><b>Settings.</b> Seven sections, one page each.</td>
    <td><img src="assets/themes.webp" alt="The Themes area with the gallery and the contrast table."><br><b>Themes.</b> Eleven built in, contrast checked for every pair.</td>
  </tr>
</table>

<p align="center">
  <img src="assets/caracol-states.webp" width="900" alt="The Trackside snail in five poses: asleep, crawling, waving a yellow flag, tucked into its shell, waving the chequered flag."><br>
  The snail in the sidebar tells you what your agents are doing.
</p>

<sub>Screenshots of the app with sample data: the people, projects and numbers are made up.</sub>

## Get the demo

The demo is for Macs with Apple silicon. Get it at **[tracksidehq.dev](https://tracksidehq.dev/download.html)**: sign in with GitHub, star this repository, and the page gives you a one-time install command for the Terminal. When downloads are paused between versions, the page says so.

- **The app is not notarized by Apple.** That is why it is installed from the Terminal: a copy downloaded with the browser is blocked by macOS when it is opened.
- **The command does not ask for your password** and does not use `sudo`. You can [read the script](https://tracksidehq.dev/install.sh) first.

## Feedback

[Issues](https://github.com/tracksidehq/trackside/issues) are the place for bugs, questions and what you would like it to do. Please do not put secrets, tokens or private code in an issue.

## What this repository is

Trackside is not open source. This repository holds the release notes and this page. The demo comes from tracksidehq.dev; the source code is not published here, and no license to it is granted.
