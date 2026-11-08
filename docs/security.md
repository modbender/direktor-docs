---
sidebar:
  order: 6
title: Security
description: How Direktor stays safe as a local editor tool — loopback-only binding, Origin validation, and the opt-in Python switch.
---

Direktor is a local, single-user editor tool. Its security model is built around that fact, and it deliberately does not ask you to copy a token or log in for local use.

## Loopback-only binding

The MCP server binds to `127.0.0.1` (loopback) only. It is not reachable from another machine on your network by default. Connecting is as simple as pasting a URL because nothing off your box can reach it.

## Origin validation

Direktor validates the `Origin` header on incoming requests and rejects cross-origin browser requests. This blocks DNS-rebinding attacks, where a malicious web page tries to drive your editor through the loopback port. This is a safety check, not authentication — there is no account or credential involved.

## Python is off by default

The `run_python` tool executes arbitrary Python inside your editor's process. Because that is as powerful as anything you could script yourself, it is **disabled by default**. You opt in explicitly under **Project Settings → Plugins → Direktor → Enable Python Tools**. See [Python & Console Tools](./python) for details.

Console commands are enabled by default, but Unreal itself blocks the destructive ones in the editor context. While Python tools are off, Direktor also refuses console commands and `capability` calls that are known routes into Python, such as `py`, `ServerExec` and `SendToConsole`. That list covers the routes Direktor knows about. It is defence in depth, not a sandbox.

## Tool permissions

A `DeniedTools` list in the project settings hides a tool, or one action of a tool, from AI clients and refuses calls to it, including calls made from `flow` or from Python. No Direktor tool can change it. Once you enable Python tools, a `run_python` script is not stopped from editing settings, so leave Python off when the list must hold.

## Recommendations

- Keep your project under version control. The AI's edits are mostly undoable, but `asset` tool calls, level loads and saves, and Python side effects are not.
- Only enable Python tools when you need them, and treat a session with Python enabled like running a script you didn't fully read.

:::caution
Direktor's local model assumes you are the only user on the machine. Exposing the loopback port to a network or the internet is not a supported configuration and removes the protection the loopback binding provides.
:::
