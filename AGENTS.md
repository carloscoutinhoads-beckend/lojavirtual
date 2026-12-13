# AGENTS.md — lojavirtual

Regras para agentes de IA e colaboradores neste repositório. Idioma de trabalho: pt-BR.

## Objetivo
Projeto de loja virtual do Coutinho, ainda em estrutura inicial. A visibilidade e o rumo do projeto são decisão dele: não mudar visibilidade, não arquivar e não publicar loja sem aprovação.

## Estrutura
- `README.md` — apresentação do projeto.
- `.github/workflows/security.yml` — Gitleaks somente leitura; `.github/dependabot.yml` — Actions semanal; `SECURITY.md` — reporte de vulnerabilidades.
- Ao adicionar código, manter HTML/CSS/JS organizado e documentar a estrutura aqui e no README. Não introduzir framework, build ou meio de pagamento sem aprovação.

## Convenções
- Commits em Conventional Commits (ex.: `docs:`, `ci(security):`, `feat:`).
- Textos visíveis em pt-BR, claros e sem promessas exageradas.
- Mudanças pequenas e revisáveis; salvar incrementalmente; não apagar nada sem aprovação.

## Segurança (inegociável)
- Nunca commitar `.env`, chave, token, senha ou qualquer segredo — nem em código, README, issue ou PR. Segredo vai para variáveis de ambiente / GitHub Secrets. Chave de pagamento nunca vai para o front-end nem para o repositório.
- Não expor dado de cliente: contato, pedido, métrica ou detalhe de integração só entra se for público e autorizado.
- Se encontrar segredo exposto, não copie o valor: reporte apenas arquivo e tipo e avise o Coutinho para rotacionar.
- Manter `.gitignore`, Gitleaks, secret scanning e push protection ativos.

## Aprovação prévia do Coutinho
Pedir aprovação antes de: publicar/deployar, apagar qualquer coisa, mudar visibilidade do repositório, enviar mensagem a terceiros, gastar dinheiro, ativar pagamento ou alterar site de cliente no ar.

## Regras de tráfego e mensuração (quando aplicável)
- Decisão com janela de 7 dias: não julgar campanha/conjunto por um dia isolado; avaliar o período de 7 dias.
- Respeitar o teto de orçamento por cliente definido pelo Coutinho; nunca ultrapassar sem aprovação.
- Nunca pausar campanha/conjunto com ROAS positivo sem aprovação explícita.
- `Contact` é diferente de `Lead`: contato iniciado não é lead qualificado; não misturar os eventos nem as métricas.
- Todo evento de conversão deve ter `event_id` único (deduplicação entre navegador e servidor); nunca reutilizar `event_id`.
