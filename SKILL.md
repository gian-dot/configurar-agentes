---
name: configurar-agentes
description: Configura num projeto a arquitetura de agentes do Gian — Opus na sessão principal planejando e revisando, Sonnet e Haiku como executores conforme a complexidade, e um planejador Opus só para frentes grandes — criando os agentes em .claude/agents, definindo o modelo em .claude/settings.json e a regra de delegação no CLAUDE.md. Use sempre que pedirem "configura os agentes", "monta a estrutura de agentes", "coloca o esquema Opus/Sonnet/Haiku aqui", "prepara esse projeto para delegar", ou quando quiserem reaplicar ou atualizar essa configuração num projeto já em curso, mesmo que não citem a palavra skill.
---

# Configurar agentes

Instala num projeto uma divisão de trabalho em que a sessão principal decide e revisa, e modelos mais baratos fazem o volume da execução.

## A arquitetura

| Camada | Modelo | Onde roda | Papel |
|---|---|---|---|
| Plano e revisão | Opus (o mais novo) | sessão principal | Entende o pedido, escreve o plano em blocos, despacha e revisa tudo antes de dar como pronto |
| Executor | Sonnet, effort medium | subagente `executor` | Executa os blocos que exigem julgamento |
| Executor rápido | Haiku, effort medium | subagente `executor-rapido` | Executa os blocos mecânicos e faz buscas |
| Planejador (opcional) | Opus, effort medium | subagente `planejador` | Só para frente grande, que atravessa várias partes do projeto: desdobra o plano mestre em blocos |

Delegar é uma escolha: vale quando o trabalho se divide em blocos grandes e independentes, ou quando gera muita leitura que não precisa ficar na sessão principal. O resto a principal faz direto. Quando delega, o caminho é: plano (principal) → execução (Sonnet ou Haiku) → revisão (principal), com o planejador no meio só em frente grande.

**Por que esse desenho.** Ele saiu da medição da primeira versão na NAVE Coletiva, em novembro de 2026. Lá, a sessão principal era o Fable 5.2 e todo pedido passava pelo planejador. O que trouxe resultado foi o método: plano com critério de pronto, teste antes do código e revisão pelo teste. Os commits de correção caíram de quase um por funcionalidade para um a cada três. O que só custou foi o resto:

- o Fable consome demais do limite mensal, e o Gian abre as sessões em Opus;
- um planejador em Opus abaixo de uma principal em Opus não economiza nada, e escrevia planos longos demais;
- a principal não ficava mais leve, porque revisava relendo os arquivos inteiros;
- cada despacho tem custo de partida, e passos miúdos multiplicavam esse custo.

Quem distribui os blocos é sempre a sessão principal. O Claude Code hoje deixa um subagente chamar outro, então os executores levam `disallowedTools: Agent`, e o planejador só tem ferramentas de leitura.

## Passo 1 — Entender o projeto

Antes de escrever qualquer arquivo, leia o suficiente para saber o que o projeto faz: o `CLAUDE.md` (se existir), a estrutura de pastas e os arquivos centrais. Os projetos do Gian nem sempre são de código (há vídeo, conteúdo, planejamento), então descreva o trabalho nos termos do projeto, sem presumir que existe build ou teste.

Anote, para usar nas descrições e na regra de delegação:
- o que o projeto produz e quais são as tarefas recorrentes;
- pastas e arquivos que importam, e os que não devem ser tocados;
- convenções (nomes, idioma, formato, tom);
- como se verifica que algo ficou certo: o comando de teste, de tipos ou de build, o render, ou a conferência manual. Isso vira o `{{COMO_VERIFICAR}}` do CLAUDE.md, e é a peça mais importante: a revisão é feita por ali.

Registre só o que você leu no projeto. Se ele for novo ou tiver pouco material, haverá pouco a anotar, e tudo bem. Não complete com suposição, porque os agentes tratam o que leem como fato. O que for essencial e não der para descobrir (por exemplo, o que não pode ser tocado) pergunte ao usuário numa única mensagem antes de seguir.

Verifique também o que já existe: `.claude/agents/`, `.claude/settings.json`, `CLAUDE.md`. A raiz do projeto é a pasta que contém `.claude/` ou o `CLAUDE.md`. Se a sessão estiver numa subpasta, suba até ela.

## Passo 2 — Criar os agentes

Os modelos estão em `assets/agents/`, ao lado deste arquivo: `executor.md`, `executor-rapido.md` e `planejador.md`. Copie-os para `.claude/agents/` do projeto e adapte a **`description` do frontmatter**. É o que a sessão principal lê para decidir a quem delegar. Mantenha a frase-base e acrescente até três exemplos de tarefas que você viu no projeto. Uma descrição genérica faz a principal delegar mal, mas um exemplo inventado é pior: se não houver tarefa real para citar, deixe só a frase-base.

Não copie o contexto do projeto para dentro dos agentes. Os subagentes já carregam o `CLAUDE.md` do projeto; a cópia gasta espaço e envelhece. Convenção importante que não estiver no `CLAUDE.md` deve ir para lá: aponte no relatório e ofereça acrescentar.

O planejador é opcional. Em projeto pequeno ou sem frentes grandes (um canal de vídeo, uma pasta de documentos), pergunte se vale criá-lo. Na dúvida, não crie: a principal planeja sozinha.

Não mude os campos `model`, `effort` e `disallowedTools` nem o restante do corpo, a não ser que o usuário peça. Os agentes usam os apelidos `opus`, `sonnet` e `haiku` de propósito, para acompanharem a versão mais recente de cada um. Só o `planejador` tem `tools` restrito a leitura, porque não deve editar nada. Os executores herdam as outras ferramentas, porque precisam delas para executar.

Se já existir um agente com o mesmo nome, mostre a diferença entre o atual e o novo e pergunte antes de substituir: o usuário pode ter ajustado o agente à mão.

## Passo 3 — settings.json do projeto

Em `.claude/settings.json` do projeto:

1. Defina `"model": "opus"`. Se o arquivo existir, acrescente a chave e preserve todo o resto. Se não existir, crie-o. O apelido acompanha o Opus mais novo que o Claude Code do computador conhece (o 5.6 pede o Claude Code 2.1.354 ou mais novo; confira com `claude --version`). Se o `model` atual for um Opus com número de versão (`claude-opus-5-5`, por exemplo, que as versões antigas desta skill gravavam), troque pelo apelido e conte no relatório. Se for outro modelo, pergunte antes de trocar.
2. **Superpowers.** O Gian desligou esse plugin para todos os projetos em `~/.claude/settings.json` (22/12/2026). Se ele estiver ligado ali ou no projeto (`"superpowers@claude-plugins-official": true` em `enabledPlugins`), recomende desligar e pergunte. O gancho dele injeta em toda sessão uma ordem, em tom de pressão, de chamar uma skill antes de qualquer resposta, o tipo de instrução que a Anthropic desaconselha nos modelos novos.

No relatório final, avise que o seletor de modelo do app desktop prevalece sobre esse arquivo.

## Passo 4 — Regra de delegação no CLAUDE.md

Insira no `CLAUDE.md` do projeto o conteúdo de `assets/claude-md-delegacao.md`, incluindo os comentários marcadores de início e fim. Troque `{{COMO_VERIFICAR}}` pelos comandos ou conferências do passo 1, completando a frase "Revise pelo que é verificável: …", por exemplo "o teste do bloco, `npx tsc -b` e o `git diff`". Se o projeto não tiver verificação automática, escreva a conferência real ("o render assistido", "a leitura contra o roteiro aprovado"). Sem essa regra, a sessão principal não sabe quando vale usar os agentes.

- Se o `CLAUDE.md` não existir, crie-o só com essa seção.
- Se existir e não tiver os marcadores, acrescente a seção no fim, sem alterar o restante.
- Se já tiver os marcadores, substitua apenas o trecho entre eles. É isso que permite rodar a skill de novo para atualizar.
- Se tiver só um dos dois marcadores, não tente adivinhar onde o trecho termina: mostre a situação ao usuário e pergunte.

Se o planejador não foi criado, tire a frase sobre ele da lista.

O `CLAUDE.md` entra inteiro em toda sessão e em todo subagente. Se passar de umas 200 linhas, diga isso no relatório e sugira levar as regras de uma área só para `.claude/rules/` (com `paths:`) e os procedimentos para skills. Não faça essa divisão sem o usuário pedir.

## Passo 5 — Conferir e relatar

Confira que:
- os agentes têm frontmatter válido (`name`, `description`, `model`);
- não sobrou nenhum `{{COMO_VERIFICAR}}`, nem a seção "Contexto deste projeto" de versões antigas da skill;
- o `settings.json` é JSON válido.

Entregue um relatório curto:
- arquivos criados e arquivos alterados;
- como as descrições foram adaptadas a este projeto;
- o que ficou em dúvida ou foi deixado como estava;
- o lembrete de que os agentes e a troca de plugin só valem em sessões abertas depois da mudança.

## Limites

Mexa apenas em `.claude/agents/`, `.claude/settings.json` e `CLAUDE.md`. Não faça commit: o usuário decide quando versionar.

Se pedirem os agentes "para todos os projetos", crie-os em `~/.claude/agents/` só com a frase-base nas descrições, e explique que agentes de projeto com o mesmo nome têm prioridade sobre os do usuário.
