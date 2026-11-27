# LP Luciano Lopes Advocacia — Previdenciário

Landing page estática (HTML/CSS/JS, sem build) — ADS BR.

- `index.html` — LP previdenciária (site `luciano-lopes`)
- `redirect.html` — obrigado → WhatsApp (11) 91159-2526, com mensagem conforme o assunto escolhido
- `config.js` — URL e chave pública do Supabase (projeto ADS BR CLIENTES `qxhnjzyhtllmtdrcyygi`)
- `app.js` — registro de visitas (`lp_visits`) e leads (`lp_leads`), UTMs, abas, FAQ e formulário
- `assets/` — imagens (Freepik, licenciadas) e logo

Fluxo: CTA → formulário (nome + WhatsApp) → grava em `lp_leads` (site `luciano-lopes`, coluna `servico` = assunto) → `/redirect` → WhatsApp.

Deploy: Vercel (projeto `lp-luciano-lopes`), sem build.

## Página trabalhista
- `trabalhista.html` (URL `/trabalhista`) — mesma estrutura do index, foco em Direito do Trabalho (site `luciano-lopes-trabalhista` no Supabase)
- `redirect-trabalhista.html` (URL `/redirect-trabalhista`) — obrigado → WhatsApp com mensagem por assunto (rescisão, horas extras, sem carteira, acidente, gestante)
- Imagens `assets/trabalhista-*.webp`: geradas por IA no Magnific/Freepik, com pessoas fictícias

## Página de família
- `familia.html` (URL `/familia`) — mesma estrutura, foco em Direito de Família (site `luciano-lopes-familia` no Supabase)
- `redirect-familia.html` (URL `/redirect-familia`) — obrigado → WhatsApp com mensagem por assunto (divórcio, pensão, guarda, união estável, inventário)
- Imagens `assets/familia-*-v2.webp`: `familia-divorcio-v2` é foto licenciada do banco Freepik (id 3952639); as demais foram geradas por IA (Nano Banana 2.1, via Magnific) com pessoas fictícias, revisadas uma a uma
