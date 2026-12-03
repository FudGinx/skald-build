# skald-build

Сборки llama-server (Windows, CUDA 12.4, RTX 30xx / sm_86) для проекта «Скальд».
Собирается здесь же, автосборщиком GitHub, из открытого кода:

- ik_llama.cpp — https://github.com/ikawrakow/ik_llama.cpp (MIT)
- llama.cpp — https://github.com/ggml-org/llama.cpp (MIT)

Свои правки лежат в `patches/<проект>/*.patch` и применяются перед сборкой.

## Сборки

| Тег | Что | Зачем |
|---|---|---|
| ik_llama.cpp-18a84aae | ik_llama.cpp, Windows, CUDA 12.4, sm_86 | проверка адаптивного числа экспертов (`-ser`) для Qwen3-30B-A3B |

SHA256 zip: `5924db0eb7c1b1bf30f8c0d41a44f19645070c0b831fcf19276fcefbe896bd3b`
| llama.cpp-9452452-… | llama.cpp + `patches/llama.cpp/0001-per-request-n-experts.patch` | число экспертов в каждом запросе (`"n_experts": 4` в теле запроса), один сервер без перезапуска |

Правка 0001 проверена на маленькой qwen3moe: запрос с `n_experts=1` даёт ровно тот же текст, что сервер, запущенный с 1 экспертом.
