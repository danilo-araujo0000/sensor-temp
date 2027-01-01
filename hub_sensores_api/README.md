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

## Diagnosticar eventos que não aparecem no painel

Em um ambiente local de teste, consulte as rotas de leitura:

```powershell
curl.exe http://localhost:5080/health
curl.exe "http://localhost:5080/sensors?limit=10"
curl.exe "http://localhost:5080/movements?limit=10"
```

- `/health` indica que a API respondeu, mas não atesta a comunicação do ESP32.
- `/sensors` lista sensores registrados; `/movements` lista os movimentos efetivamente armazenados, do mais recente para o mais antigo. Uma lista vazia não significa necessariamente falha da API.

Ao investigar o retorno de um `POST /movements` enviado pelo firmware, confira também o campo `stored` no JSON. O código HTTP sozinho não é suficiente:

| HTTP | Valor relevante | Significado |
| --- | --- | --- |
| 201 | `stored: true` | O movimento foi registrado no SQLite. |
| 202 | `stored: false`, `reason: cooldown_active` | O mesmo sensor ainda está no intervalo de 20 segundos. |
| 202 | `stored: false`, `reason: sensor_disabled` | O sensor está desabilitado. |
| 404 | `reason: sensor_not_registered` | O identificador não consta no cadastro. |
| 404 | `reason: schedule_day_blocked`, `schedule_alternate_blocked` ou `schedule_time_blocked` | A programação do sensor impediu o registro. |
| 400 | `error: sensor_id_required` | O identificador está ausente ou vazio. |
| 401 | `error: unauthorized` | A autenticação do dispositivo falhou. |

Quando houver `cooldown_active`, consulte `retry_after_seconds` antes de interpretar eventos próximos como perdidos. O registro de um movimento pode também disparar automações e capturas de câmera; não gere movimentos artificiais em produção. Use apenas uma instalação isolada, sem integrações reais, para testar a gravação de eventos.

Implementação: [server.py](server.py), funções `insert_movement` e `do_POST`.

## Dados persistentes e backup

O servidor resolve os caminhos a partir do diretório de `server.py`, independentemente de onde o comando Python foi iniciado.

| Arquivo ou diretório | Conteúdo |
| --- | --- |
| `sensor_events.db` | Banco SQLite com sensores, movimentos, contatos, configurações, comandos e logs dos dispositivos. |
| `snapshots/` | Arquivos de imagem e vídeo associados aos eventos, separados do banco. |
| `.env` | Configuração local das integrações e da limpeza automática de mídias. Use `.env.example` como referência. |

Para fazer uma cópia completa para manutenção:

1. Pare o servidor de forma normal antes da cópia, evitando registros novos durante o backup.
2. Copie o banco e, se existirem, os arquivos auxiliares SQLite associados ao banco, o diretório `snapshots/` e a configuração `.env` para um local privado e protegido.
3. Confira a restauração primeiro em uma cópia isolada do projeto, com integrações externas desativadas e sem dispositivos reais conectados. Inicie o servidor de teste e verifique se os registros e as mídias esperados aparecem.

Não copie apenas o arquivo do banco enquanto o servidor estiver gravando; use um backup consistente do SQLite se precisar manter o serviço ativo. Não publique o banco, os snapshots, as configurações locais nem os backups no Git: podem conter dados pessoais e credenciais.

## Compilar o firmware

```powershell
arduino-cli compile --fqbn esp32:esp32:esp32s3 --build-path '.\.arduino-build' .
```
