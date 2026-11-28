# llama.cpp Quantization & Serving Reference

## 1. GGUF Quantization Cheat Sheet

| Format   | Approx. Bits | Relative Size | Recommended Use                                   |
| -------- | -----------: | ------------- | ------------------------------------------------- |
| `Q8_0`   |          8.0 | Largest       | Near-lossless reference / evaluation              |
| `Q6_K`   |          6.5 | Large         | High quality with moderate memory savings         |
| `Q5_K_M` |          5.5 | Medium-Large  | Quality-critical coding and reasoning             |
| `Q4_K_M` |          4.5 | Medium        | **Default balance** of speed, RAM, and accuracy   |
| `Q3_K_M` |          3.5 | Small         | Fitting large models (32B–70B+) into tight memory |
| `Q2_K`   |          2.5 | Tiny          | Extreme memory limits (noticeable quality loss)   |

## 2. Serving OpenAI-Compatible Endpoint

```bash
llama-server \
  -m models/model.Q4_K_M.gguf \
  --host 127.0.0.1 \
  --port 8080 \
  -c 8192 \
  -ngl 99
```

Test request:

```bash
curl http://127.0.0.1:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "local-model",
    "messages": [{"role": "user", "content": "Hello"}],
    "temperature": 0.7
  }'
```

## 3. Grammar-Constrained Output (CLI)

```bash
llama-cli -m models/model.Q4_K_M.gguf -p "Extract JSON:" --grammar-file grammars/json.gbnf
```
