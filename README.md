# UAI Market News Backend (Railway)

Backend FastAPI que lê a NewsAPI, detecta notícias fortes, prevê direção (UP/DOWN) e envia push via Firebase.
Agendado para rodar **entre 08:30 e 12:00 (America/Sao_Paulo)** a cada N segundos (padrão 120).

## Deploy no Railway (Docker)
1) Crie um projeto no [Railway](https://railway.app/).
2) Crie um **Novo Serviço** > **Deploy from GitHub** (ou **Deploy from Tar/Zip** usando este pacote Zip).
3) Nas **Variables**, defina:
   - `NEWSAPI_KEY` = sua chave (ex.: `1e11eccfc8744bdaa674ba94edb7fa20`)
   - (Opcional) `FIREBASE_CREDENTIALS_JSON` = conteúdo do service account JSON do Firebase **em uma única linha**.
     - Alternativa: `FIREBASE_CREDENTIALS_B64` com o JSON em Base64.
   - `DEFAULT_MODE` = `conservative` (padrão) ou `aggressive`
   - `WINDOW_START` = `08:30`
   - `WINDOW_END` = `12:00`
   - `POLL_SECONDS` = `120`
4) Railway detectará o `Dockerfile` e iniciará o serviço. A API sobe em `/health`.

## Endpoints úteis
- `GET /health` → status e modo atual
- `POST /run-once` → força uma varredura imediata
- `POST /push` → envia push manual (JSON: {title, body, topic})

## Firebase (push)
- No Firebase Console, crie um projeto e gere um **Service Account** (chave JSON).
- Copie todo o conteúdo do JSON e coloque em `FIREBASE_CREDENTIALS_JSON` (sem quebras de linha) **ou** em Base64 no `FIREBASE_CREDENTIALS_B64`.
- Os tópicos padrão são:
  - `market-news-conservative`
  - `market-news-aggressive`

No app Android, inscreva o usuário no tópico desejado.

## Rodando local
```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
export NEWSAPI_KEY=...  # sua chave
uvicorn app.main:app --reload
```
