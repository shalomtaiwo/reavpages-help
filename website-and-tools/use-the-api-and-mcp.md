# Use the API and MCP

Let AI tools read your docs, or read and write them from your own code.

## Let AI tools read your published docs

Your docs site has its own MCP server. Add this address in Claude, Cursor or any other MCP client:

```
https://your-address.reavpages.com/_mcp
```

It needs no key, because it only shows what's already public. The exact address is under **Integrations → API & MCP**.

## Make an API key

You need a key to write, or to read drafts. Only owners and admins can make one.

1. Go to **Integrations → API & MCP**.
2. Select **New API key**.
3. Name it after what it's for, such as "Claude" or "Release script".
4. Turn on **Can write** only if it needs to change pages.
5. Select **Create key** and copy it straight away. You can't see it again.

<Warning>
Treat a key like a password. Don't put it in code that other people can read. If one leaks, delete it on the same page.
</Warning>

A key acts as the person who made it, so it stops working if they leave the workspace.

## Connect an AI tool to your workspace

With a key, an AI tool can search, write and update pages, drafts included. Use this address, and send the key as a Bearer token:

```
https://app.reavpages.com/mcp
```

## Use the REST API

```bash
curl https://app.reavpages.com/api/v1/pages \
  -H "Authorization: Bearer YOUR_API_KEY"
```

| Request | What it does |
| --- | --- |
| `GET /sections` | List your sections |
| `GET /pages` | List pages |
| `GET /pages/{id}` | Read a page as Markdown, draft and published |
| `GET /search?q=` | Search your docs |
| `POST /pages` | Make a page |
| `PATCH /pages/{id}` | Change a page |
| `POST /pages/{id}/publish` | Publish a page |

New and changed pages stay drafts unless you ask to publish them.
