# Hub de Sensores

Projeto separado do firmware principal.

## O que faz

- O ESP32 lê o nome e a senha da rede Wi-Fi de `config.local.h`.
- Monitora varios sensores de movimento.
- No boot, registra os sensores no backend.
- Depois envia apenas o `sensor_id` quando detecta movimento.
- O servidor Python resolve o resto e grava tudo em `SQLite`.
- A API aplica o cooldown de 20 segundos por `sensor_id`.

## Arquivos

- `hub_sensores_api.ino`: firmware do ESP32.
- `server.py`: API HTTP + SQLite.

## Endpoint

- `POST /sensors/register`
- `POST /movements`
- `GET /health`
- `GET /sensors?limit=50`
- `GET /movements?limit=50`

## Configuração do firmware

No diretório `hub_sensores_api`, copie [`config.example.h`](config.example.h) para `config.local.h` antes de compilar. O sketch inclui esse arquivo, que fica fora do Git.

- Em `config.local.h`, preencha `WIFI_SSID`, `WIFI_PASSWORD`, `DEVICE_ID` e `url_default`. Use em `url_default` a URL base do servidor que o ESP32 consegue acessar, sem acrescentar `/sensors/register` nem `/movements`: o firmware monta essas rotas.
- A lista de sensores fica em [`sensores_config.h`](sensores_config.h).
- Não publique o `config.local.h` nem copie as credenciais para o sketch ou para o README.

## Executar o servidor

```powershell
python .\server.py
```

Servidor padrao na porta `5080`.

## Compilar o firmware

```powershell
arduino-cli compile --fqbn esp32:esp32:esp32s3 --build-path '.\.arduino-build' .
```
