![AYCO Traker](capa.png)

# AYCO Traker

Atendimento automático no WhatsApp, com menus e transferência para uma pessoa.

**Situação:** Piloto em número de teste · **Desde:** 2026 · **Tipo:** Atendimento no WhatsApp

> Este repositório é a apresentação do projeto. O código-fonte é privado porque se trata de um produto em uso. Posso mostrar o código em uma conversa.

## O problema

Pequenos negócios perdem conversa fora do horário e repetem as mesmas respostas o dia todo.

## O que faz

- Menus, arquivos e agenda pelo WhatsApp
- Pausa automática quando uma pessoa responde
- Portal separado para cada empresa
- Chaves guardadas com criptografia

## Como se organiza

```mermaid
flowchart LR
  Z[WhatsApp] --> E[Evolution API]
  E --> T[Traker em Node.js]
  T --> F[Menus, arquivos e agenda]
  T --> H[Pausa quando uma pessoa responde]
```

## Uma decisão difícil

O robô usa menus e respostas prontas. É previsível, e a dona do negócio sabe exatamente o que será dito.

## Tecnologias

Node.js, Evolution API, n8n, Webhooks

## Minha parte

Fundador. Desenhei o fluxo de conversa do primeiro piloto e as regras de transferência para uma pessoa, e conduzi o desenvolvimento.

O código foi escrito com apoio de Claude Code e Codex.
