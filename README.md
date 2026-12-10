# Hub de sensores

Este repositório reúne o firmware, o servidor HTTP e o painel web do hub de sensores. Os arquivos principais estão em `hub_sensores_api/`.

| Componente | Arquivo | Função |
| --- | --- | --- |
| Firmware | [hub_sensores_api.ino](hub_sensores_api/hub_sensores_api.ino) | Código executado no dispositivo. A saída serial usa 115200 baud. |
| Servidor | [server.py](hub_sensores_api/server.py) | Recebe e organiza eventos, serve o painel e usa SQLite. |
| Painel | [dashboard.html](hub_sensores_api/templates/dashboard.html) | Interface web servida pelo hub. |
| Dependências Python | [requirements.txt](hub_sensores_api/requirements.txt) | Lista de pacotes do servidor. |

## Conferir o servidor

Com o servidor já iniciado em um ambiente de testes, abra `http://localhost:5080/` para acessar o painel e `http://localhost:5080/health` para checar a resposta HTTP. O endpoint de saúde não substitui um teste com um sensor real enviando eventos.

O banco `sensor_events.db` fica junto ao `server.py`. Preserve-o ao migrar uma instalação e use apenas dados fictícios em testes. O servidor escuta em todas as interfaces por padrão: restrinja a porta à rede de teste e não versionize credenciais locais.
