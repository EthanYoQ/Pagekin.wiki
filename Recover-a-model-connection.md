# Recover a model connection in Pagekin 1.5.5

Start in **Settings → AI Models** with a short practice prompt and a disposable book. Keep a working model profile while troubleshooting a new one.

| Symptom | What to check | What success looks like |
| --- | --- | --- |
| Provider says it only offers `/v1/responses` | Select **OpenAI Responses** for the generation profile in 1.5.5. Enter the API base and model ID specified by the service. | Test connection succeeds, then a short practice prompt returns text. |
| You have a Chat Completions or local Ollama endpoint | Keep **OpenAI-compatible**. With Ollama on the same PC, check that it is running, the model is pulled, and the base is `http://127.0.0.1:11434/v1`. | The profile can list the local model and generate on the practice prompt. |
| HTTP 200 is followed by an HTML page or a JSON error | Compare the URL with the provider's documented API base. A login or proxy page can be served with status 200. | Pagekin's connection test shows a valid model response. |
| Drafting works, but reference search or import fails | Check the separate retrieval and reranking profiles. For an OpenAI-compatible embedding endpoint, configure the embedding model separately. | The practice project can import a small public text and retrieve a known phrase. |
| A writing step keeps using the previous model | Inspect **Models by stage** and identify whether the step has a separate profile. | A short retry in the practice project uses the profile you selected for that step. |

Keep the provider name, protocol, model ID, exact Pagekin version and redacted error when asking for help. Remove API keys and unpublished manuscript excerpts.

The linked release documents the behavior. The pull request records a UI run with a test endpoint. A successful test with one provider does not establish another provider's behavior.

- [Download Pagekin 1.5.5](https://github.com/EthanYoQ/Pagekin/releases/tag/v1.5.5)
- [Responses implementation and test evidence](https://github.com/EthanYoQ/Pagekin/pull/1138)
- [Ask a setup question](https://github.com/EthanYoQ/Pagekin/discussions/categories/q-a)

## 中文速查

生成端点只支持 `/v1/responses` 时，在 1.5.5 的「设置 → AI 模型」为生成模型选「OpenAI Responses」。Ollama 和支持 Chat Completions 的接口仍用对应的 OpenAI 兼容协议。写作正常、资料检索失败时，另外核对检索和重排模型。遇到网页或 JSON 报错时，先对照服务商文档核对 API 根地址。提交求助前去掉密钥和未公开稿件。
