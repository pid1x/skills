## What it does

`diagram` draws a diagram on tldraw.com through the tldraw MCP server, checks it in the browser and exports it as a dark-mode PNG for a PR, a ticket or a spec. The board stays in your tldraw workspace, so you can edit it by hand afterwards.

A diagram answers one question the text around it raises, and its title is that question. A change with nothing to order or compare gets no diagram.

## When to reach for it

Type `/diagram`, or the agent reaches for it on its own when a PR, ticket or spec explains a flow, access rights or a state change.

## Prerequisites

- The tldraw MCP server (`https://mcp.tldraw.com/mcp`), signed in with your tldraw account.
- Claude in Chrome on the browser where you are logged in to tldraw.com.
- A line in the project's agent file naming the tldraw workspace and where pictures go for a PR and for a ticket.

## Common questions

**Why does the board have to be open in Chrome?**

The server reads and edits a board only while it is open in a visible tab.

**Why a screenshot instead of a file export?**

tldraw.com's content security policy blocks sending the image out of the page. The skill lets tldraw render its own dark-mode export and saves a screenshot of that, so the picture has screen resolution.

**Where does the picture go?**

The skill leaves that to the project. Its agent file names the place: a branch for PR pictures, an upload for the issue tracker.

## It's working if

- The board exists in the project's workspace, named after the ticket or PR.
- The picture is dark, complete and readable without the surrounding text.
- The PR or ticket shows the picture next to the sentence it supports.

## Where it fits

A reach-for-it-anytime standalone. It produces the picture and hands over to whatever writes the PR body or the ticket.
