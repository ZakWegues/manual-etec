# Manual ETEC

Plataforma web de apoio a estudantes da ETEC, com informações e materiais organizados em uma interface feita com React e TypeScript.

Acesse a versão publicada: [etec-aid-hub.vercel.app](https://etec-aid-hub.vercel.app).

## Tecnologias

- React e TypeScript
- Vite
- Supabase
- Tailwind CSS e shadcn/ui

## Rodar localmente

Requer Node.js e npm.

```bash
npm ci
npm run dev
```

Para gerar e visualizar a versão de produção:

```bash
npm run build
npm run preview
```

Também estão disponíveis `npm run lint` e `npm run test`.

## Configuração do Supabase

O projeto usa estas variáveis Vite:

```env
VITE_SUPABASE_PROJECT_ID=
VITE_SUPABASE_PUBLISHABLE_KEY=
VITE_SUPABASE_URL=
```

Como variáveis com prefixo `VITE_` ficam acessíveis no navegador, use somente dados públicos do cliente. Não coloque chaves privilegiadas, como `service_role`, aqui.
