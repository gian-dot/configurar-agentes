<!-- configurar-agentes:inicio -->
## Delegação de agentes

A sessão principal planeja, decide e revisa. Delegue quando o trabalho se divide em blocos grandes e independentes, ou quando a tarefa produz muita leitura que não precisa ficar aqui (busca ampla, log de teste). Edição pontual, correção, tarefa de poucos arquivos ou passos que dependem um do outro a sessão principal faz direto: cada subagente recomeça do zero e custa essa partida.

- **`executor`** (Sonnet): bloco que exige julgamento. **`executor-rapido`** (Haiku): bloco mecânico, busca ampla, rodar comando e relatar. **`planejador`** (Opus): só frente que atravessa várias partes do projeto.
- O pedido leva o que o subagente não tem como saber: objetivo, arquivos e trechos que você já conhece, o que mudar, o que não tocar e o critério de pronto. Ele carrega este arquivo, mas não vê a conversa.
- Blocos independentes vão juntos, em paralelo; blocos que tocam os mesmos arquivos, um de cada vez. Quem despacha é sempre a sessão principal.
- Se o `executor-rapido` parar por ambiguidade, mande o bloco ao `executor`. Se o `executor` parar, resolva você: o problema é do plano.
- Revise pelo que é verificável: {{COMO_VERIFICAR}}. O relatório do subagente é uma declaração, e não uma prova. Não refaça o que ele fez; abra o arquivo inteiro só se a verificação levantar dúvida.
- O que não foi verificado é dito como não verificado.
<!-- configurar-agentes:fim -->
