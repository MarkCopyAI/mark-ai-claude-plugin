# Mark AI plugin for Claude

This plugin connects Claude to [Mark AI](https://markcopy.ai), a platform for writing content that stays consistent with your brand.

With it, Claude can:

- Write emails, LinkedIn posts, and presentation outlines in your brand voice
- Save drafts to Mark AI and export them to Word
- Run your Mark AI workflows and show you the results
- Check a text against your brand guide
- Find your documents and search your knowledge base

## Sign in

The first time Claude uses a Mark AI tool, you sign in with your Mark AI account and pick one workspace. Claude only sees that workspace.

Writing, workflows, and brand checks use Mark AI credits from that workspace, the same as in the Mark AI app.

## Your data

The plugin talks only to `https://mcp.markcopy.ai/mcp`. It sends no data anywhere else. See the [privacy policy](https://markcopy.ai/privacy) and [terms](https://markcopy.ai/terms).

## Install in Claude Code

From a marketplace:

```
/plugin marketplace add <path-or-git-url-of-this-repo>
/plugin install mark-ai@mark-ai
```

Or load it for one session from a local copy:

```
claude --plugin-dir /path/to/mark-ai-claude-plugin
```

## Skills

| Skill | Use it to |
| --- | --- |
| `write-on-brand` | Write content in your brand voice |
| `run-content-workflow` | Run a Mark AI workflow |
| `brand-check` | Check a text against your brand guide |
| `find-documents` | Find documents and search your knowledge base |

## Help

See [markcopy.ai/help](https://markcopy.ai/help).

## Logo

No logo is included yet. Before submitting, add the official Mark AI logo as a square PNG (512 to 2048 px, under 2 MB) at `.claude-plugin/icon.png`.

## License

MIT. See [LICENSE](LICENSE).
