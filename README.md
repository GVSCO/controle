# Controle Financeiro + Bônus — Gustavo

App único, integrado: controle financeiro (jan-jun/2026) + tracker de bônus/tickets puxado direto do Google Sheets.

## Como funciona
- Ao abrir o app, ele busca automaticamente os tickets da sua planilha (publicada como CSV) e cruza os pendentes com a projeção de caixa
- Os dados ficam em cache no localStorage — funciona offline com o último dado sincronizado, e mostra a data/hora da última sincronização
- Botão "🔄 Atualizar da planilha" na aba Bônus força uma nova busca a qualquer momento

## Abas
- **Dashboard** — fluxo de caixa mensal e evolução do saldo em conta (jan-jun)
- **Padrões & Alertas** — cobrança duplicada da COHAB, fatura acima da meta, despesas recorrentes
- **Contracheque** — histórico jan-jun com bônus vs. salário base
- **Bônus a Receber** — tickets ao vivo da planilha (ID, serviço, data, %, valor, status)
- **Projeção** — cruza os tickets pendentes (por mês do serviço) com os gastos fixos e a saída da renda da Julia
- **Plano de Ação** — 5 ações concretas com impacto estimado

## Importante sobre a planilha
- A coluna "Data" na planilha é a data do **serviço** (gun/log), não a data de pagamento do bônus — historicamente leva 1-2 meses até aparecer no contracheque. O app já avisa isso na aba Projeção.
- Se você mudar o link de publicação da planilha, atualize a constante `BONUS_CSV_URL` no início do `<script>` do arquivo HTML.

## Hospedar no GitHub Pages
```bash
git init
git add .
git commit -m "init: controle financeiro + bonus tracker integrado"
git branch -M main
git remote add origin https://github.com/SEU_USUARIO/controle-financeiro.git
git push -u origin main
```
Depois em **Settings → Pages → Source → main / root** → Save.
Acesse em: `https://SEU_USUARIO.github.io/controle-financeiro/controle-financeiro.html`

Funciona igual no celular e no PC — e como busca a planilha ao vivo, qualquer ticket novo que você adicionar no Sheets aparece automaticamente na próxima vez que abrir o app (ou ao clicar em Atualizar).
