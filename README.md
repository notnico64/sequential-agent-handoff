# Sequential Agent Handoff

A handover workflow for people who use different AI coding assistants on the same project.

## Problem

When I switched assistants, the next one could see the project files but didn't know why I had made a decision or which checks were still open. I had to explain the work again, and an old suggestion could easily be mistaken for an approved task.

## Solution

Each assistant leaves a short handover note with the last result and the next step. A separate record keeps the decisions and their reasons. For example, an assistant can suggest a change, but it stays on the proposals list until I approve it for the roadmap.

## My role

I defined what I needed to know when work resumed, which decisions needed my approval and what the next assistant should verify before continuing.

## AI-assisted workflow

AI coding agents helped turn these rules into written instructions, templates and a Python setup script. The person running the project supplies the facts and reviews the handover.

## Current status

The workflow and setup script are available in this repository. The script can preview changes and add missing documents to an existing project. It offers four layouts, from a small local project to an app with a separate server. For deployed projects, the instructions ask the assistant to record which version is actually running.

[Read the workflow](SKILL.md) · [See the setup script](scripts/bootstrap_project.py)
