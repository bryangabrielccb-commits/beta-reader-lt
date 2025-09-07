# Deploy Rápido — Backend PIX Manual (Beta Reader)

## Render.com (recomendado)
1) Crie um repositório no GitHub apenas com esta pasta `backend/`.
2) No Render > New > Web Service > Conecte ao seu repositório.
3) Build command: `npm install`
4) Start command: `node server.js`
5) Environment Variables:
   - `PROVIDER=manual`
   - `ADMIN_TOKEN=<sua-senha-forte>`
   - `PORT=10000` (Render define automaticamente, então pode não precisar)
6) Deploy. Teste: GET `/api/health` → `{ ok: true, provider: "manual" }`

## Docker (Railway/EC2/VPS)
```bash
docker build -t beta-reader-backend .
docker run -e PROVIDER=manual -e ADMIN_TOKEN=SUA_SENHA -p 4000:4000 beta-reader-backend
```

## Endpoints
- `POST /api/create-charge` → { id, brcode, status:'pending' }
- `GET /api/check/:id` → { status: 'pending' | 'paid' }
- `POST /api/admin/mark-paid` { id, token } → { ok:true }  // liberação manual
- `POST /api/withdraw` { key, value } → { ok:true }

> Dica: Configure o front para chamar `https://SEU_BACKEND/api/...` (ou use proxy `_redirects` no Netlify).
