# Route a first request with DeepSeek Harness

This walkthrough uses the DSH `web` profile and the Intelligent Router's default group. Use DSH 0.2.0-rc.2 or later with at least one already working provider model. The provider list in the router comes from your DSH profile.

## Install and check the loader

```bash
dsh plugin --profile web add github:XHToken/dsh-intelligent-router
cd ~/.dsh/profiles/web
./node_modules/.bin/dsh web --port 3082
```

Stop an already-running DSH web process before starting the local profile binary. In the web UI, open **Settings → Built-in plugins → LLM Router**. The [installation walkthrough](../.agents/skills/dsh-router-examples/examples/01-install-verify/) shows what the plugin settings look like.

## Use the default route

1. In **LLM Router**, add one model that you have already run directly in DSH. Select **order**, then save.
2. In a new chat, choose **AUTO – Intelligent Router**, then send a simple prompt such as `Reply with the word ready.`
3. Return to the router settings and check the request count for the group and member. Reload the settings page to confirm the group is still present.
4. Add a second working model if you want to try failover. Use the [failover example](../.agents/skills/dsh-router-examples/examples/05-failover/) on a test profile, then check which member handled the request.

For an Ollama setup, the [route-group walkthrough](../.agents/skills/dsh-router-examples/examples/02-configure-route-group/) shows how to add `ollama/SparkLLM/Spark-X2.5-1.7B` when that exact model is already configured in DSH. Keep your provider and model identifiers aligned with the picker. The [annotated profile example](../cordis.patch.yml.example) covers groups, fallback, and quota settings.

## SkillHub and Astron Agent

**SkillHub in DSH**

1. Follow the [SkillHub DSH guide](https://github.com/iflytek/skillhub/blob/main/docs/dsh-integration-en.md) and install a skill into the profile running above.
2. Start a fresh chat with **AUTO – Intelligent Router** and ask for a task that explicitly uses the installed skill.
3. Check the chat trace for skill invocation and **LLM Router** for the selected member and its request count.

**The same model service in Astron Agent**

1. Use a model server that exposes an OpenAI-compatible API reachable from both applications. Keep its base URL, served model ID, and any credentials handy.
2. Add the provider and served model in DSH, then choose that provider and model in the router group.
3. In Astron Agent, add the model as a custom model in the console and select it in an LLM node. Run the node once to confirm the model returns the expected output. See the [Astron Agent feature FAQ](https://github.com/iflytek/astron-agent/blob/main/faq/features.md) for model configuration.
4. Requests sent through `auto` use the DSH routing rules. The Astron Agent LLM node calls its configured model endpoint directly, with routing configured in that environment.
