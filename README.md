# form — Workout Form Coach

Coach visual de exercícios: analisa vídeos de treino inteiramente no navegador (MediaPipe
PoseLandmarker), oferece uma biblioteca de 23 exercícios reais e um planejador semanal
inteligente — tudo em português do Brasil, sem enviar vídeo, pose, altura, peso ou plano
para nenhum servidor.

## Rodando localmente

```bash
npm install
npm run dev
```

Acesse `http://localhost:3000` (redireciona para `/analisar`).

## Scripts

```bash
npm run build   # build de produção (Next.js)
npm run lint    # eslint
npm run test    # vitest — catálogo, vídeos externos, planejador e detecção do afundo
```

## Publicando

O projeto é um app Next.js padrão, pronto para deploy serverless (ex.: Vercel):

```bash
npm run build
```

Depois publique com a plataforma de sua preferência (`vercel deploy`, Netlify, ou qualquer
host compatível com Next.js). Nenhuma variável de ambiente ou chave de API é necessária — o
planejador roda com regras locais e a análise de vídeo roda no navegador do usuário.

## Arquitetura

- `app/` — três superfícies: `/exercicios`, `/rotina`, `/analisar` (ponto de entrada em `/`).
- `lib/catalog.ts` — catálogo embutido dos 23 exercícios (fonte de fallback obrigatória).
- `lib/pose/` — geometria de ângulos, detecção de repetições/passadas e regras de feedback.
- `lib/planner.ts` — planejador semanal determinístico, sem IA externa.
- `components/` — UI dividida por superfície (`analyze/`, `exercises/`, `planner/`).

## Limitações reais conhecidas

- O modelo de pose (`pose_landmarker_lite`) e o runtime wasm do MediaPipe são carregados de
  CDNs públicas (`storage.googleapis.com`, `cdn.jsdelivr.net`) na primeira análise — é
  necessário acesso à internet nesse momento, mesmo que o processamento em si rode no
  dispositivo depois de carregado.
- O catálogo é embutido no código (fallback obrigatório do briefing). Uma camada de banco
  (SQLite/D1 + Drizzle) para persistência do catálogo não foi implementada nesta entrega —
  não havia um alvo de deploy serverless real disponível para configurá-la, e o catálogo
  embutido já cobre o requisito de fallback.
- Os limiares de ângulo (agachamento, flexão, rosca, afundo) seguem exatamente os valores
  do briefing; eles não foram calibrados com testes em vídeos reais de usuários variados,
  então ajustes finos de sensibilidade podem ser necessários com uso real.
- "Minhas análises" mostra um aviso de que o histórico ainda depende de conta — não há
  persistência entre sessões, como pedido.
