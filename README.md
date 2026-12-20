# Erika Fernandes · Nail Designer

Site com agendamento online real: calendário, horários, bloqueio de datas, painel admin e envio para o WhatsApp. React + Vite (frontend) e Node + Express (backend; dados salvos em arquivo JSON, sem instalar banco).

## 1. Instalar e abrir
1. Instale o **Node.js 18+** (nodejs.org).
2. Extraia o ZIP e abra a pasta no VS Code (Arquivo > Abrir Pasta).
3. No terminal do VS Code (Ctrl+'):
   ```
   npm run install:all
   npm run dev
   ```
4. Abra http://localhost:5173 (a API roda em http://localhost:3001).

## 2. Onde alterar
| O quê | Arquivo |
|---|---|
| Nome, WhatsApp, Instagram, endereço, horários do rodapé | `frontend/src/data/config.js` |
| Procedimentos, preços, durações | `frontend/src/data/services.js` |
| Lista de fotos da galeria | `frontend/src/data/gallery.js` (também alimenta a faixa de fotos) |
| Depoimentos | `frontend/src/data/testimonials.js` |
| Cores e fontes | `frontend/src/styles/main.css` (variáveis no topo) |
| Título e SEO | `frontend/index.html` |

**WhatsApp:** só dígitos com DDI+DDD, ex.: `5511987654321`.

## 3. Fotos
Coloque seus arquivos em `frontend/public/images/`:
- `hero.jpg` (foto principal) e `sobre/erika.jpg`
- `services/`: manicure.jpg, gel.jpg, banho-gel.jpg, alongamento.jpg, manutencao.jpg, nail-art.jpg, blindagem.jpg
- `gallery/`: unha-01.jpg ... unha-08.jpg (ou ajuste os nomes em `gallery.js`)

Enquanto uma foto não existir, aparece um espaço elegante no lugar.

## 4. Agenda (painel admin)
Acesse `http://localhost:5173/#admin`. Senha padrão: `erika123`. **Troque** copiando `backend/.env.example` para `backend/.env` e editando `ADMIN_KEY`.
- Horários por dia da semana (ex.: `09:00, 10:30`); vazio = não atende.
- Bloqueio de datas (folgas e feriados).
- Lista e cancelamento de agendamentos.

Datas passadas e horários ocupados não podem ser escolhidos, e o servidor recusa reservas duplicadas.

## 5. Publicar
1. `npm run build --prefix frontend` gera `frontend/dist`.
2. Hospede o backend (Render, Railway ou VPS) com `npm start --prefix backend`, defina `ADMIN_KEY` e use disco persistente em `backend/data`.
3. Hospede `frontend/dist` (Netlify, Vercel) com regra de proxy de `/api` para o backend.
