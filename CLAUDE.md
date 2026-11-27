@AGENTS.md

# Economia de tokens: aviso de novo chat

- Conversas longas gastam muitos tokens, porque cada mensagem reenvia todo o histórico.
- Quando a conversa ficar longa, ou quando o assunto mudar para uma tarefa diferente, avise o usuário em uma linha que é um bom momento para começar um novo chat, e pergunte se ele quer.
- Só depois de um "ok" do usuário, gere um resumo curto para colar no próximo chat, com: objetivo, o que já foi feito, decisões tomadas, arquivos ou links importantes e próximos passos.
- Não gere o resumo sem o ok, e não repita o aviso se o usuário recusar na mesma conversa.

# Economia de tokens: modelo mais adequado

- No começo de cada tarefa, e sempre que o tipo de trabalho mudar no meio da conversa, diga em uma linha qual modelo é mais adequado e por quê.
- Haiku: tarefas simples e repetitivas (formatar, resumir, reescrever, consultas rápidas).
- Sonnet: uso geral (copy, relatórios, análises, código comum).
- Opus: só para raciocínio difícil (estratégia complexa, depuração pesada, projetos grandes).
- Só avise quando o modelo atual não for o melhor. Se já estiver no modelo certo, não diga nada. Não repita o aviso se o usuário recusar.
- Lembre que quem troca o modelo é o usuário (seletor do chat ou /model).
