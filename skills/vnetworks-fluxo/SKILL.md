---
name: vnetworks-fluxo
description: Use para entregar uma mudança de software em PRs pequenos, com testes e verificação da branch de destino.
---

# Do pedido à homologação

Edição pública do fluxo de desenvolvimento. Use as regras e os destinos do projeto atual. Esta skill não concede autorização de publicação, merge ou implantação.

1. **Localize a entrega.** Leia as instruções do projeto. Confira `git status -sb`, `git rev-parse HEAD` e `git worktree list`. Compare o commit com a referência remota e os PRs abertos. Não descarte trabalho local nem reimplemente uma mudança que está em outra branch.
2. **Defina uma prova.** Escreva uma frase com o comportamento observável e outra com o que fica de fora. Para corrigir um erro, reproduza-o com um teste que falhe pelo motivo esperado.
3. **Isole a mudança.** Trabalhe numa branch própria. Para tarefas paralelas, separe também os bancos, volumes e portas. Use dados fictícios e desative envios externos nos testes. Informe esses limites a cada agente delegado.
4. **Valide.** Faça a menor alteração que resolve o problema. Rode o teste inicial e as regressões relacionadas. Revise permissões, segredos e migrações antes de publicar. Confira `git diff --cached --check` e leia o diff preparado.
5. **Entregue.** Se autorizado, abra o PR contra a base combinada. Registre o que mudou, como testar e como reverter. Confira o CI na revisão correta. Após um merge autorizado, verifique o estado remoto. Uma implantação exige verificação separada no serviço.

## Exemplo de diagnóstico

Se uma tela não aparece no menu, compare a versão em execução com a branch, a rota, a configuração do recurso e as permissões. Teste com um perfil autorizado e outro sem acesso. Não conceda privilégios extras para esconder a falha.

## Resposta

Informe revisão, testes executados, estado do PR e o que ainda não foi validado. Diferencie alteração local, publicação, merge e implantação.
