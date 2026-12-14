# Sensor Temp

Este repositório reúne **dois sketches diferentes**. Use o diretório do componente que pretende compilar; o hub não é uma dependência do sketch da raiz.

| Quero trabalhar em… | Onde começar |
| --- | --- |
| Dispositivo com tela circular e leitura de temperatura | [sensor-temp.ino](sensor-temp.ino) e [mapa de GPIOs da tela GC9A01](tabela_gpios_tela_circular.md). |
| Hub ESP32 de sensores de movimento | [hub_sensores_api.ino](hub_sensores_api/hub_sensores_api.ino) e [documentação do hub](hub_sensores_api/README.md). |
| API, painel e armazenamento do hub | [server.py](hub_sensores_api/server.py), [dependências Python](hub_sensores_api/requirements.txt) e [painel web](hub_sensores_api/templates/dashboard.html). |

## Primeiro teste do hub, sem hardware

1. Use um ambiente de teste. No diretório `hub_sensores_api`, instale as dependências com `python -m pip install -r requirements.txt` e inicie o servidor com `python server.py`.
2. Abra `http://localhost:5080/health` para conferir se o servidor responde e `http://localhost:5080/` para abrir o painel. O teste HTTP não valida detecção de movimento nem comunicação com um ESP32.
3. Para testar o firmware depois, use [config.example.h](hub_sensores_api/config.example.h) como referência para o `config.local.h` que o sketch inclui. Mantenha suas configurações locais fora do Git e não exponha a porta do ambiente de teste na internet.

As funções descritas em [resumo do projeto](resumo%20do%20projeto.md) são a visão do dispositivo, não uma lista de recursos já verificados.
