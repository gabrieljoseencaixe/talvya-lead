# Talvya Lead Intelligence — Fase 1

## 1. Criar o projeto (no seu computador)
npx create-next-app@latest talvya --typescript --tailwind --app --eslint
cd talvya && npm i @supabase/supabase-js @supabase/ssr

## 2. Supabase
1. Crie um projeto em supabase.com
2. SQL Editor → cole e execute supabase/banco_completo.sql (junta 0001 + 0002), uma única vez
3. Crie .env.local:
   NEXT_PUBLIC_SUPABASE_URL=...
   NEXT_PUBLIC_SUPABASE_ANON_KEY=...
   (nunca exponha a service_role key no navegador)

## 3. Próximos passos da Fase 1
- Login/cadastro (Supabase Auth) → chamar rpc('create_organization')
- Layout com menu lateral (roxo/branco/preto/azul-marinho)
- Tela de usuários e convites (admin)
- Teste de isolamento: 2 empresas, confirmar que uma não lê a outra

## Notas
- ai_analyses → será intelligence_analyses (Fase 3), junto de intelligence_recommendations e notifications.
- Sem IA externa: pontuação e recomendações via regras SQL/TypeScript.
