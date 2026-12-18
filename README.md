# IA_Skill

Coleção de **Vitor Luiz** para agentes de IA em português brasileiro. Cada pasta contém uma skill independente no formato `SKILL.md`.

| Skill | Exemplo de pedido |
| --- | --- |
| [clean-code-para-agentes](skills/clean-code-para-agentes/SKILL.md) | Revise este diff e indique só os problemas que dificultam os testes. |
| [playbook-de-agente](skills/playbook-de-agente/SKILL.md) | Transforme minha conferência semanal de pedidos em um playbook. |
| [vnetworks-fluxo](skills/vnetworks-fluxo/SKILL.md) | Descubra por que a correção do PR ainda não aparece na homologação. |
| [zoe-microfone](skills/zoe-microfone/SKILL.md) | Minha voz sai em outro idioma só nas chamadas. Como isolar a causa? |

## Como usar

```sh
git clone https://github.com/vitorluiz/IA_Skill.git
cd IA_Skill
```

Leia o `SKILL.md` escolhido e copie a pasta inteira para o diretório de skills do seu agente. Por exemplo, para instalar o playbook no Claude Code sem sobrescrever uma versão existente:

```sh
mkdir -p ~/.claude/skills
test ! -e ~/.claude/skills/playbook-de-agente && cp -R skills/playbook-de-agente ~/.claude/skills/
```

Abra uma nova sessão e experimente o pedido da tabela. Se o seu agente não carregar skills automaticamente, anexe o `SKILL.md` como instrução da tarefa.

## Origem

- **Clean Code para agentes**: adaptação de conteúdo de juliacardoso.dev, com transcrição revisada por Vitor.
- **Playbook de agente**: adaptação do método “Um agente, uma pasta”, do JP Labs.
- **VNetworks Fluxo** e **Zoe Microfone**: edições públicas dos procedimentos locais, sem configurações privadas. Os exemplos não autorizam operações em ambientes reais.
