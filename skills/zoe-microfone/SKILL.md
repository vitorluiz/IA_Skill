---
name: zoe-microfone
description: Use quando a voz sair baixa, repetir trechos ou mudar de idioma na transcrição em Linux com PipeWire.
---

# Microfone ou transcrição?

Antes de mudar o ganho, separe a entrada física, o aplicativo de chamada e o reconhecimento de fala. Se a transcrição estiver ambígua, confirme a intenção por texto. Não trate fala incerta como autorização para alterar o sistema.

## Triagem sem alterar configurações

1. Pergunte em qual aplicativo ocorre a falha e qual idioma é esperado. Use uma frase curta e neutra, como “A janela está aberta”.
2. Compare um arquivo de voz conhecido no transcritor local com a mesma frase dita ao vivo, com consentimento. Não envie áudio a terceiros. Se ambos errarem, verifique o idioma e o modelo antes do microfone.
3. Se apenas a fala ao vivo falhar, confira `wpctl status` e `wpctl get-volume @DEFAULT_AUDIO_SOURCE@`. Identifique a fonte física e compare com a selecionada pelo aplicativo. Uma fonte de monitor pode capturar a saída dos alto-falantes. Use o ID do nó atual, não o número de série.
4. Se a gravação local estiver boa e só a chamada falhar, confira a permissão do aplicativo, a entrada escolhida e o transcritor da sessão. Não aumente o ganho por tentativa.

## Ajuste e prova

Registre o estado original. Só com autorização, altere um parâmetro por vez. Repita a frase na mesma posição e compare ruído, cortes e palavras reconhecidas. Se piorar, restaure o ajuste e confirme o estado. Não guarde gravações sem consentimento.

Relate o que foi medido, o que mudou e qual teste ainda falta. Sem acesso ao microfone, declare essa limitação.
