# Expressway plugin for Claude Code

This plugin points Claude Code at Expressway's sign-in address. Installing it adds only that address to Claude Code. Nothing from this repository runs on your computer, and it holds no secret, key or password.

You sign in to Expressway in your browser. Claude Code can then read some of what your Expressway account can see, and never more. It can only read. It cannot change anything in Expressway.

## Before you start

Connecting an AI client works only while Expressway has it turned on. When it is off, the AI clients page in your Expressway account says so. That page also lists the clients you have connected and lets you disconnect them.

## Install in Claude Code

In a Claude Code session, on version 2.1.275 or later, type:

```
/plugin install expressway --marketplace Expressway-Tech/expressway-ai-plugin
```

Or, from your computer's terminal, on version 2.1.292 or later, run:

```
claude plugin install expressway --marketplace Expressway-Tech/expressway-ai-plugin
```

On older versions, type these two commands in a Claude Code session:

```
/plugin marketplace add Expressway-Tech/expressway-ai-plugin
/plugin install expressway@expressway
```

In a session, if Claude Code asks you to confirm the marketplace or choose where to install, confirm and choose Install for you.

To see which version you have, run `claude --version` in your terminal.

Then start a new Claude Code session, type `/mcp`, select the server named `plugin:expressway:expressway`, and sign in from its menu. Your browser opens Expressway, where you sign in and approve the connection. Approve only a connection you started yourself.

If your browser does not return to Claude Code after you approve, copy the full address from your browser's address bar and paste it into Claude Code when it asks.

This repository gives steps for Claude Code only.

## What this repository holds

- `.claude-plugin/marketplace.json` lists one plugin, named expressway, and where it is in this repository.
- `plugins/expressway/.claude-plugin/plugin.json` holds the plugin's name, version and one-line description.
- `plugins/expressway/.mcp.json` tells Claude Code to connect to Expressway at `https://api.expressway.ai/ai`.

It also holds this README, the LICENSE, and a CODEOWNERS file that names who must approve any change to this repository.

## What your AI client can read

Your AI client only reads, and it reads as you and only as you. The AI clients page in your Expressway account shows what your clients can read now, in each company.

What your AI client reads goes to the company that makes it, such as Anthropic. That company keeps it under the terms of your account there, and may use it to train its models. Use an account your company approves, and ask your company admin if you are not sure. Admins of your companies can see that you connected a client and can disconnect it.

Claude Code has other tools on your computer, and text in what it reads, such as a store name, can steer it.

## Disconnect

To disconnect a client, open the AI clients page in your Expressway account, choose Disconnect next to the client, and confirm. After that the client cannot read anything more. What it already read stays with the AI service. Removing the plugin from Claude Code does not end the connection in Expressway, so disconnect it on the AI clients page as well.

After you sign in, Claude Code keeps your sign-in on this computer. A connection lasts up to one year unless it is disconnected first, so disconnect it when you stop using it.

If your account has an email address, Expressway emails you each time a client is connected to your account. If you did not connect it, disconnect it, then choose Sign out of every device on the Security page of your Expressway account. That ends every connection and every signed-in session.

## Report a security problem

Email support@expressway.ai. Do not report a security problem in a public place, such as an issue in this repository.

## License

MIT. See [LICENSE](LICENSE).
