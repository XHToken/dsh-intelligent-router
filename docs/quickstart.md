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

The [SkillHub DSH guide](https://github.com/iflytek/skillhub/blob/main/docs/dsh-integration-en.md) covers installing and using SkillHub from DSH. Skill installation and router-provider setup have separate verification steps.
