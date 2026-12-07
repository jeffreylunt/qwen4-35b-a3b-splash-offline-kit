# Qwen4-35B-A3B Splash offline kit

A mirror of everything needed to bring up [Splash](https://github.com/incoai/splash)
with **Qwen4-35B-A3B** on a Mac that cannot reach `huggingface.co`, reassembled
from GitHub release assets.

Upstream sources (versions of record):

| Component | Source | SHA-256 |
| --- | --- | --- |
| DFlash2 draft (BF16) | [`RadixArk/Qwen4-35B-A3B-Dflash2`](https://huggingface.co/RadixArk/Qwen4-35B-A3B-Dflash2) → `model.safetensors` | `50dd263ecee4e8e8ec26c1a7c3d3b9630450305483c35cad2f4b60cb7ad3dc9d` |
| Target, 4-bit GGUF (part 1 of 2) | [`unsloth/Qwen4-35B-A3B-GGUF`](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) → `UD-Q4_K_M/Qwen4-35B-A3B-UD-Q4_K_M-00001-of-00002.gguf` | `e726deb276e49404c7f4c9f9b095755f658504fc7a2debd81c23f50be45f7d76` |
| Target, 4-bit GGUF (part 2 of 2) | same repo → `UD-Q4_K_M/Qwen4-35B-A3B-UD-Q4_K_M-00002-of-00002.gguf` | `419b93856e79a6f2338160d98d3b6b75042c57786af92c3010405b7b808dc4b4` |
| Vision projector | same repo → `mmproj-BF16.gguf` | `db3ccef727493272bd338ca87a3e186caaf5fe442118de1c561f7e07ac15a70e` |

GitHub caps a release asset at 2 GiB, so the two GGUF files are split into
1,992,294,400-byte parts (last part shorter). The target itself ships as a
split-GGUF pair — after reassembly the two `-of-00002` files must stay beside
each other. `config.json` for the draft and for the base model live in this
repository at the paths shown below.

## 1. Get the parts

```sh
mkdir -p ~/splash-kit/Qwen4-35B-A3B-Dflash2 ~/splash-kit/Qwen4-35B-A3B-GGUF
cd ~/splash-kit
gh release download v1 --repo jeffreylunt/qwen4-35b-a3b-splash-offline-kit
```

No `gh`? Every file is also a plain URL:

    https://github.com/jeffreylunt/qwen4-35b-a3b-splash-offline-kit/releases/download/v1/<part-name>

## 2. Reassemble and verify

```sh
cd ~/splash-kit
cat Qwen4-35B-A3B-UD-Q4_K_M-00001-of-00002.gguf.part-* > Qwen4-35B-A3B-GGUF/Qwen4-35B-A3B-UD-Q4_K_M-00001-of-00002.gguf
cat Qwen4-35B-A3B-UD-Q4_K_M-00002-of-00002.gguf.part-* > Qwen4-35B-A3B-GGUF/Qwen4-35B-A3B-UD-Q4_K_M-00002-of-00002.gguf
mv mmproj-BF16.gguf Qwen4-35B-A3B-GGUF/
mv Dflash2-model.safetensors Qwen4-35B-A3B-Dflash2/model.safetensors

# config.json for each model (from the repo, not the release)
curl -fsSL -o Qwen4-35B-A3B-Dflash2/config.json \
  https://raw.githubusercontent.com/jeffreylunt/qwen4-35b-a3b-splash-offline-kit/main/Qwen4-35B-A3B-Dflash2/config.json
curl -fsSL -o Qwen4-35B-A3B-GGUF/config.json \
  https://raw.githubusercontent.com/jeffreylunt/qwen4-35b-a3b-splash-offline-kit/main/Qwen4-35B-A3B-GGUF/config.json

shasum -a 256 Qwen4-35B-A3B-Dflash2/model.safetensors \
              Qwen4-35B-A3B-GGUF/Qwen4-35B-A3B-UD-Q4_K_M-00001-of-00002.gguf \
              Qwen4-35B-A3B-GGUF/Qwen4-35B-A3B-UD-Q4_K_M-00002-of-00002.gguf \
              Qwen4-35B-A3B-GGUF/mmproj-BF16.gguf
```

The four hashes must match the table above. Do not continue if they do not.

## 3. Install Splash (Homebrew, from GitHub — no Hugging Face involved)

```sh
brew install incoai/tap/splash
```

Qwen4-35B-A3B needs Splash **1.7.6 or newer** (1.7.7+ recommended — it caches
multi-turn state for Qwen4). Apple silicon M3 or newer, macOS 26.4+.
UD-Q4_K_M weights are ~33 GB: a **48 GB+** unified-memory Mac is the comfortable
target; on a 36 GB Mac this quant leaves almost no headroom for KV cache — use
a smaller quant from the same unsloth repo instead (not in this kit).

## 4. Prepare the model offline

`splash serve --model` takes Hub repo IDs, so local files go through the
installer's public entry point (`splash serve` would otherwise ask the Hub):

```sh
ROOT="$(brew --prefix splash)/libexec"
cd ~/splash-kit
PYTHONPATH="$ROOT" "$ROOT/python/bin/python3" -P -c '
from install.local import prepare_local_model
print(prepare_local_model(
    "Qwen4-35B-A3B-GGUF/Qwen4-35B-A3B-UD-Q4_K_M-00001-of-00002.gguf",
    draft="Qwen4-35B-A3B-Dflash2",
    mmproj="Qwen4-35B-A3B-GGUF/mmproj-BF16.gguf",
))'
```

The target is part 1 of the split pair; part 2 lies beside it, which is what
`prepare_local_model` wants. It prints the prepared model directory. For text
only, drop `mmproj=` and add `language_only=True`.

## 5. Serve

```sh
ROOT="$(brew --prefix splash)/libexec"
PYTHONPATH="$ROOT" "$ROOT/python/bin/python3" -P -m server.server \
    "<prepared directory from step 4>" \
    --model unsloth/Qwen4-35B-A3B-GGUF --binary "$ROOT/engine/splash" --port 8000
```

Open <http://127.0.0.1:8000>, or `splash opencode` / `splash hermes` / `splash claude`.

## Notes

- The draft directory must hold `config.json` and the BF16 `model.safetensors`
  together — that is the layout above.
- Splash refuses whole-BF16/F16/F32 GGUFs; `UD-Q4_K_M` is the quant the
  production :8025 server runs.
- M1/M2 Macs: official Splash never runs there. Use the `paperniuk/splash` m1
  port (<https://github.com/paperniuk/splash>, branch `m1` plus the Qwen4
  commits — `310faed` or newer) and the same prepare/serve flow with that
  build's `ROOT`.
- If the Mac can reach the Hub even once, none of this is needed:
  `splash serve --model unsloth/Qwen4-35B-A3B-GGUF:UD-Q4_K_M` downloads the
  same files itself.
- Upstream engine docs: <https://github.com/incoai/splash> — DEVELOPMENT.md,
  sections "Local model files" and "Drafts".