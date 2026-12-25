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
