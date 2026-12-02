# skald-build

Сборки llama-server (Windows, CUDA 12.4, RTX 30xx / sm_86) для проекта «Скальд».
Собирается здесь же, автосборщиком GitHub, из открытого кода:

- ik_llama.cpp — https://github.com/ikawrakow/ik_llama.cpp (MIT)
- llama.cpp — https://github.com/ggml-org/llama.cpp (MIT)

Свои правки лежат в `patches/<проект>/*.patch` и применяются перед сборкой.
