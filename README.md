# pix-curto — Encurtador de links Pix (Tamandaré Tintas)

Link curto para pagamento via PIX. O caixa gera o Pix no Gerador, o sistema
salva o código completo numa planilha (Google) com um apelido curto, e o
cliente recebe um link pequeno:

```
https://tamandarett.github.io/pix-curto/?ref=ABC123
```

Ao abrir, esta página busca o código do apelido no Apps Script e abre a
página de pagamento (`pix-pagina`). Se o link passou da validade real do
Pix (24 horas), mostra uma página de expirado em vez da página de pagamento.

## Como funciona

```
Gerador (painel/pix) --salva--> Apps Script --grava--> Planilha (Links Pix)
Cliente abre ?ref=ABC123 --> index.html --busca--> Apps Script --devolve--> código
index.html --redireciona--> pix-pagina/?codigo=... (página de pagamento)
```

## Arquivos

- `index.html` — a página do redirecionador (único arquivo do repo).
- O Apps Script e a planilha ficam no Google, fora deste repo.

## Configuração (passo a passo)

1. Criar a planilha nova no Google ("Links Pix"), aba `links`, com o
   cabeçalho: `apelido | codigo | criado_em | loja`.
2. Criar o Apps Script novo (código em `Code.gs`, no workspace do projeto),
   trocar `PLANILHA_ID` pelo ID da planilha e implantar como app da Web
   ("Executar como: Eu", "Acesso: Qualquer pessoa").
3. Copiar a URL `/exec` do script e colar em `SCRIPT_URL` no `index.html`.
4. Ativar o GitHub Pages deste repo (branch `main`, pasta `/`).

## Regras

- O sistema antigo de apelidos (`painel/pix/r.html` e `codex44/r.html`)
  continua intocado; este projeto começa do zero e não depende dele.
- A mensagem do WhatsApp diz 12 horas (para o cliente pagar rápido), mas
  a validade real aplicada aqui é de 24 horas, que é a validade do Pix no banco.
- Um apelido serve para um único Pix e nunca é reutilizado.
