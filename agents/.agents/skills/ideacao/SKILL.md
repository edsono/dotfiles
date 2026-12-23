---
name: ideacao
description: Fase de ideação, anterior à spec. Use quando o usuário invocar
  /ideacao <tema> [texto] para registrar, refinar e discutir uma lista de
  ideias em docs/ideias/<tema>.md, sem planejar nem alterar código.
argument-hint: <tema> [ideias ou comentários]
disable-model-invocation: true
---

# Ideação

Fase anterior à spec. O usuário e o agente montam e amadurecem, aos
poucos, uma lista de ideias sobre um tema. Só quando o usuário decidir, a
lista vira spec (skill `spec-pt-br`) e depois plano.

## Argumentos

- `/ideacao <tema> <texto>`: acrescenta ou refina ideias do tema.
- `/ideacao <tema>`: retoma o tema e mostra o estado atual e as perguntas
  em aberto.
- `/ideacao` sem argumentos: lista os temas existentes em `docs/ideias/`.

O tema é o nome do arquivo, em minúsculas e com hífens, sem acentos
(ex.: `chamada`, `painel-diretoria`). Arquivo: `docs/ideias/<tema>.md`,
na raiz do repositório atual.

## Regras invioláveis

- **Único arquivo que pode ser criado ou alterado:**
  `docs/ideias/<tema>.md`. Nunca editar código, templates, migrations,
  configuração ou outros documentos durante a ideação.
- **Nada de plano, spec ou implementação** sem pedido explícito do
  usuário. Não entrar em plan mode, não criar spec, não delegar
  implementação. Quando a lista parecer madura, no máximo perguntar se o
  usuário quer transformá-la em spec.
- **Investigação só de leitura:** pode ler código, documentos e consultar
  bancos com SELECT para embasar propostas; nunca rodar comandos que
  alterem estado (servidor, migrations, git, escrita em banco).
- Não commitar o arquivo de ideias, salvo pedido do usuário.

## O que fazer a cada invocação

1. Ler `docs/ideias/<tema>.md` se existir; senão, criá-lo com a
   estrutura abaixo.
2. Incorporar o que o usuário trouxe: novas ideias, respostas a perguntas,
   descartes, correções. Reescrever itens quando o entendimento mudar, em
   vez de só empilhar texto.
3. Investigar o que for necessário para propor algo concreto: o que já
   existe no código, restrições, impactos, alternativas. Registrar o que
   importa em "Descobertas".
4. Para cada ideia nova, registrar uma proposta objetiva (recomendação
   primeiro; alternativas só se o trade-off for real).
5. Transformar dúvidas em **perguntas de decisão numeradas**, com opções
   (a, b, c) e a recomendada indicada. Mover para "Decisões" o que o
   usuário responder.
6. Responder no chat de forma curta: o que mudou no arquivo, propostas
   principais e as perguntas em aberto (numeradas, no máximo três por vez).

## Estrutura do arquivo

```markdown
# Ideação: <Tema legível>

Status: em ideação · Atualizado em AAAA-MM-DD

## Contexto

Problema, origem e onde aparece no sistema.

## Ideias

### 1. <Título curto>

- Status: aberta | decidida | descartada
- Pedido: o que o usuário quer, nas palavras dele.
- Proposta: o que o agente recomenda.
- Observações: impactos, dependências.

## Perguntas em aberto

1. <Pergunta> (a) … (b) … — recomendação: (a).

## Decisões

- AAAA-MM-DD: <decisão> (ideia N).

## Descobertas

- <Fato apurado no código/dados, com caminho de arquivo>.
```

## Forma

- Português do Brasil, com acentos. Seguir a skill
  `markdown-pt-br-lint-safe` para a forma do Markdown.
- Datas absolutas (AAAA-MM-DD), nunca "hoje" ou "ontem".
- Manter o arquivo enxuto: consolidar e reescrever, não duplicar.
