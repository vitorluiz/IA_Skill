---
name: clean-code-para-agentes
description: Use ao escrever, revisar ou refatorar código para que agentes de IA (Claude Code etc.) consigam ler, testar e alterar com segurança. Aplica 13 práticas de Clean Code pensadas para o leitor-agente (arquivos pequenos, nomes únicos para grep, comentários com o porquê, tipos, testes de um comando, erros com contexto). Use também ao montar CLAUDE.md/AGENTS.md e README de arquitetura.
---

# Clean Code para a era da IA

Fonte: vídeo de juliacardoso.dev (transcrição revisada pelo Vitor). Não é regra dogmática: aplique ao código que você está escrevendo ou revisando e aponte o que foge delas.

## Premissa: entenda o leitor
O agente faz `grep`, abre um arquivo e lê um pedaço (Claude Code: ~2.000 linhas por leitura). Quanto mais contexto, pior a atenção. Escreva para esse leitor.

## As 13 práticas
1. **Funções e arquivos pequenos.** Arquivo abaixo de 500 linhas, idealmente 200 a 300; função que caiba numa leitura só.
2. **Responsabilidade única.** Uma classe de 800 linhas com 3 responsabilidades é pior que 3 de 250; o agente mexe numa sem quebrar as outras.
3. **Nomes únicos.** Bom nome é o que se acha no `grep`. `handler` dá 300 resultados; `calcular_frete_expresso` dá 1.
4. **Comentário com o porquê.** Bug que aconteceu, regra de negócio, número da issue ou do commit. É contexto que o agente usa.
5. **Tipos explícitos.** Type hints/TypeScript: sem eles o agente adivinha entrada e saída. Às vezes tipar rende mais que refatorar.
6. **Não se repita (DRY).** Com duplicação o agente atualiza uma cópia e esquece as outras. Valor repetido vira constante única.
7. **Testes que o agente roda sozinho.** Um comando, sem setup manual, saída previsível. TDD como obrigação técnica.
8. **Pastas previsíveis.** Siga a convenção do framework para o agente deduzir onde ficam model, view etc.
9. **Injeção de dependência.** Receba o colaborador (ex.: e-mail sender) por parâmetro e troque por um fake no teste. Sem isso o agente não testa.
10. **Sem aninhamento profundo.** Guard clause e retorno antecipado. 2 níveis custam bem menos atenção que 4.
11. **Erro com contexto.** "Invalid input" não diz nada; mostre valor recebido e formato esperado, para achar o problema sem abrir mais arquivos.
12. **Formatação automática.** Formatador no pre-commit (Prettier, Black, Ruff, gofmt). Estilo não se discute; inconsistência gasta token.
13. **Corte o comentário óbvio.** `// incrementa i` em cima de `i++` é token jogado fora.

## O que o Uncle Bob não previu (projeto, não código)
- Arquivo de regras para o agente (`CLAUDE.md` / `AGENTS.md`): curto, relido a cada pedido.
- README com a arquitetura (diagrama ASCII ou Mermaid).
- Log estruturado.
- Comandos de validação fixos.
- Setup que roda de novo sem quebrar (idempotente).

## Como aplicar
- **Escrevendo código:** siga as práticas sem comentar cada uma.
- **Revisando:** liste só as violações reais, com arquivo:linha, ordenadas por impacto para o agente (testabilidade e tamanho de arquivo primeiro). Não proponha refatoração ampla que o usuário não pediu.
- **Projeto novo ou sem regras:** sugira o bloco "o que o Uncle Bob não previu".
