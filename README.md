# Agenda de Férias CTIC

Página estática de inclusão e acompanhamento de férias, licenças e banco de horas por equipe, com login Google e banco de dados em tempo real no Firebase.

- **App:** https://renatochavesp-gif.github.io/ferias-ctic/
- **Banco de dados e login:** Firebase (projeto `ferias-ctic`, plano gratuito Spark, Firestore em `southamerica-east1`)
- **Hospedagem:** GitHub Pages (arquivo estático, sem build)

## Estrutura

```
index.html       # app inteiro (HTML + CSS + JS), usa o SDK do Firebase no navegador
firestore.rules  # cópia das regras de segurança publicadas no console
```

## Como funciona o acesso

- Login via "Entrar com o Google" (Firebase Authentication).
- Só lê ou grava quem tem documento em `autorizados/{email}` (ou é o administrador definido nas regras).
- Para liberar alguém: na aba **Equipes & colaboradores**, preencha o e-mail da pessoa e clique em **Salvar**. O app cria e remove o documento em `autorizados` sozinho.

## Banco de dados

Coleções: `equipes`, `colaboradores` (com o mapa `saldos` por ano), `ferias` (férias, licença, banco de horas e trabalha no recesso) e `autorizados`. O saldo restante é sempre calculado a partir dos lançamentos em `ferias`.

## Cuidados

- A configuração do Firebase no `index.html` (`apiKey` etc.) é pública por natureza; quem protege os dados são as regras.
- O plano gratuito não faz backup automático.
