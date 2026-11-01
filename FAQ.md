# FAQ

### Is BOS production-ready?

It is version 3.0.2, used by the BSH desktop app. The engine has retry classification, a rate
limiter, a circuit breaker, per-run metrics and a sandbox, and the repository's CI runs the tests,
clippy, rustdoc, the extension-example verifier and both binding pipelines. Judge it the way you
would judge any dependency: read [Architecture](Architecture), run the examples, and check the
[changelog](https://github.com/open1s/bos/blob/main/CHANGELOG.md).

### Do I need an API key? Can I use a local model?

You need a model endpoint. Any server that speaks the OpenAI chat-completions API works — point
`base_url` at it (vLLM, LM Studio, llama.cpp's server, a gateway, or a hosted vendor). Named
vendors also work: OpenAI, Anthropic, NVIDIA NIM, Google AI, OpenRouter. See
[Configuration](Configuration).

### Which Python and Node versions are supported?

Python 3.9+, Node.js 12.22+ (14.17+ recommended). Prebuilt native binaries ship for macOS
(arm64), Linux (x86_64, aarch64) and Windows (x86_64).

### Is there a desktop app for Windows?

BSH targets **macOS and Linux**. The extension runtime and its tests run on Windows CI, but the
shell is not the primary target and Windows process limits are not implemented yet.

### Where do API keys live in the app?

Values that must not sit in plain text go into the app's vault (`~/.bos/bsh/.vault.bin`), sealed
with Argon2id + XChaCha20-Poly1305. There is no plaintext fallback. Scripts use
`~/.bos/conf/config.toml` or environment variables.

### Is there a hosted service?

No. BOS runs where you run it. There is no required cloud, no telemetry endpoint you must talk to,
and no account to create.

### How do I write an extension?

Start with [Extensions](Extensions), then copy the shortest example that matches your work —
`hello` (declarative), `process-echo` (a CLI), `wasm-echo`, `extism-echo`, `mcp-echo` (an existing
server). `bsh ext validate` and `bsh ext mock` let you iterate without installing anything.

### Why does `bsh` fail to build with a Zig error?

The terminal pane builds a vendored Ghostty, which needs **Zig 0.16** exactly. Put it on `PATH`,
or set `ZIG=/path/to/zig-0.16`.

### Why is a terminal command refused before it runs?

The terminal policy is a real gate, not a warning: a line can be denied before the shell sees it.
The refusal names the rule. See
[Terminal policy](https://github.com/open1s/bos/blob/main/docs/bsh-terminal-policy.md).

### How is this different from other agent frameworks?

[Why BOS / BSH](Comparison) compares it axis by axis, including where something else is the right
choice.

### How do the Python and JavaScript APIs stay consistent?

Three static guards run on every pull request — see the last section of [Comparison](Comparison)
and [API Reference](API-Reference).

### What is the license?

MIT OR Apache-2.0, at your option.

---

Still stuck? [Open a discussion](https://github.com/open1s/bos/discussions) or an
[issue](https://github.com/open1s/bos/issues).
