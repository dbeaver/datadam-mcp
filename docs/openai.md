# Package the DataDam plugin for OpenAI

From the repository root, run this command to package the committed `chatgpt` directory with `plugin.json` and `mcp.json` at the ZIP root:

```sh
git archive --format=zip --output=datadam-openai.zip HEAD:chatgpt
```

Upload `datadam-openai.zip` to [OpenAI Plugins](https://platform.openai.com/plugins).
The server uses OAuth dynamic client registration. Keep reviewer credentials out of the archive and provide them in the [submission portal](https://developers.openai.com/plugins/deploy/submission).
