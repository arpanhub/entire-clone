# Entire Clone

A learning rebuild of Entire: a tool that keeps the AI agent conversation behind each commit. This glossary fixes the words used for Entire's concepts and for our own project.

## Language

### The products

**Entire**:
The existing product by the company Entire, which we are studying and cloning.
_Avoid_: using "entire" for our own project

**Capture CLI**:
The local command-line tool that records sessions and links them to commits. It needs no server.
_Avoid_: client, agent, plugin

**Forge**:
The hosted side of Entire: git hosting, the web viewer, search, and Trails.
_Avoid_: backend, platform, cloud

### Capture

**Agent**:
An AI coding tool whose work is being recorded, such as Claude Code.
_Avoid_: assistant, bot, model

**Session**:
One continuous conversation between a person and an agent.
_Avoid_: chat, conversation, run

**Transcript**:
The agent's own record of a session: prompts, replies and tool calls.
_Avoid_: log, history

**Checkpoint**:
A stored copy of a session's transcript and metadata, tied to one commit.
_Avoid_: snapshot, save point

**Checkpoint trailer**:
The line in a commit message that names the commit's checkpoint.
_Avoid_: tag, footer, link

### Forge

**Trail**:
Entire's replacement for a pull request: a unit of intended work, reviewed by people and agents before merging.
_Avoid_: PR, merge request

**Mirror**:
A repository on the forge that copies a GitHub repository, with GitHub remaining the source of truth.
_Avoid_: fork, clone

### Project

**Release**:
A published, installable version of our capture CLI.
_Avoid_: deploy (reserved for running servers)
