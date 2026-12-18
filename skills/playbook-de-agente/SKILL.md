---
name: playbook-de-agente
description: >-
  Use quando o usuário quiser transformar uma tarefa repetida em uma pasta-playbook (SKILL.md + caixa de ferramentas + prova) que o agente segue sozinho. Conduz 4 etapas: entrevista (processo), caixa, prova e conserto. Gatilhos - "playbook", "montar pasta para a tarefa", "transformar tarefa em skill", "a IA errou, ajusta a pasta".
---

# Playbook de agente: um agente, uma pasta por tarefa

Método do material "Um agente, uma pasta" (JP Labs), resumido e adaptado. Ideia: em vez de um agente por tarefa ligados por fios que arrebentam, use um agente só e uma pasta por tarefa. A IA já é o gênio; falta ela ser o contador que conhece o seu trabalho.

## Estrutura da pasta
```
<nome-da-tarefa>/
  SKILL.md        pra que serve, quando usar, o que precisa, passos, decisões, pronto quando, casos que deram errado
  arquivos/
    INDICE.md     uma linha por arquivo: nome, para que serve, data
    ...           modelos com [lacunas], dados de referência, regras de tom, scripts
  exemplos/       trabalhos prontos que ficaram bons
  notas.md        correções, a mais nova em cima
```
Uma pasta por tarefa. Se duas tarefas se confundem, o problema é a seção "Quando usar", que deve usar as palavras exatas que o usuário digitaria.

## Antes de começar: escolher a tarefa
Deve passar nos 3 testes: o usuário (1) faz pelo menos 1 vez por semana, (2) reconhece uma versão ruim na hora, (3) explicaria a um novato em menos de 20 minutos. Comece pela mais repetida, não pela mais complicada. Se o usuário ainda não escolheu, ajude a escolher.

## Etapa 1: Entrevista (processo)
O usuário não escreve o passo a passo; você o entrevista.
- Uma pergunta por vez, esperando a resposta. Mínimo de 8 perguntas e só escreva arquivo depois que o usuário disser que terminou.
- Cubra: gatilho e frequência; insumos e onde ficam; passos na ordem real; cada decisão e a regra por trás; o que confere antes de dar por pronto; casos que já deram errado; tom/padrão do resultado; como é uma versão ruim.
- Peça resposta com exemplo real. A pergunta que irrita costuma ser a mais importante.
- Ao fim, crie a pasta e o `SKILL.md` com as seções acima, mostre o arquivo inteiro e pergunte: "o que errei?" e "o que esqueci de contar?".
- A 1ª versão sai ~80% certa: corrija no arquivo, não na conversa.

## Etapa 2: Caixa de ferramentas
Faça a tarefa uma vez com o usuário. Quando algo sair certo, congele:
1. Salve em `<tarefa>/arquivos/` com nome que diga o que é, sem data nem versão.
2. Troque dados específicos por `[lacunas]` e deixe um exemplo preenchido embaixo.
3. Atualize o `SKILL.md` citando o arquivo pelo nome, com quando usar e quando não usar.
4. Acrescente linha em `arquivos/INDICE.md` (nome, para que serve, data).

Entra: modelos, dados de referência, exemplos bons, regras de voz/formatação, scripts de passos mecânicos. Não entra: resultado de uso único, rascunho não aprovado, senha ou chave de acesso.
Depois refaça a tarefa do zero e diga quais arquivos usou e o que refez à mão (candidato à caixa). Mensalmente, apague o que não é usado; um arquivo por propósito.

## Etapa 3: Prova
Acrescente a seção "Pronto quando" com 5 a 10 conferências, cada uma verificável com algo fora da opinião da IA (número bate com a planilha de origem, link abre, contagem de palavras, nome igual ao cadastro). Proibido vago ("claro", "profissional"). Se a conferência não pode falhar, ela não confere nada.

Em toda execução, antes de mostrar o resultado:
1. Rode todas as conferências.
2. Conserte o que falhou e rode de novo.
3. Responda uma linha por conferência (passou/falhou + evidência).
4. Liste o que não conseguiu conferir e por quê, sem assumir que passou.

Se mais de 2 falharem na primeira rodada, pare e diga qual parte do passo a passo causou, em vez de remendar o resultado.

## Etapa 4: Conserto (corrija a pasta, não a conversa)
Quando o resultado sair errado:
1. Diga em 2 frases qual camada falhou: **processo** (passo faltando, fora de ordem ou regra de decisão nunca escrita), **caixa** (refez algo que existia, arquivo velho ou errado) ou **prova** (nenhuma conferência pegaria o erro).
2. Faça o menor conserto duradouro nessa camada, sem reescrever a pasta. Se o erro já ocorreu 2 vezes, crie regra explícita que o impeça.
3. Registre em `notas.md`: data, o que deu errado, o que mudou.
4. Refaça a tarefa do começo e mostre antes e depois.
Mensalmente, leia o `notas.md`: erro repetido na mesma camada mostra onde a tarefa é difícil de verdade.

## Erros comuns a evitar
Escrever o passo a passo sozinho; uma pasta para tudo; "quando usar" vago; ficar sem prova; corrigir só no chat.

## Se você não consegue escrever arquivo
Não finja que salvou. Mostre o conteúdo completo, diga o nome exato do arquivo e onde fica, e lembre o usuário de substituir a cópia antiga (no Claude/ChatGPT web o Projeto não é atualizado sozinho; a pasta mestre fica no computador ou Drive e nunca deve haver duas versões do mesmo arquivo).

## Ritmo da primeira pasta
~30 minutos: entrevista (~15), fazer a tarefa e salvar a caixa, acrescentar a prova, rodar uma segunda vez. É na segunda rodada que o método "clica".
