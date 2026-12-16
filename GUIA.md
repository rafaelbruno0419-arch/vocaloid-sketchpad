# Sketchpad Vocal — Estúdio de traços

Aplicação web original, autocontida e offline para rabiscar melodias num editor musical. Não usa bibliotecas, fontes, imagens ou serviços externos; o som é produzido localmente com Web Audio e não imita vozes oficiais.

## Como abrir

Abra `index.html` num navegador moderno. Não há instalação, compilação, conta, servidor ou conexão necessária. No Android, abra o arquivo com o Chrome ou outro navegador compatível; permita áudio após tocar em **Tocar**.

## Como usar

- Escolha Miku, Teto, Rin ou Len; cada personagem usa cor e timbre de sintetizador próprios.
- Toque e arraste na grade. A posição horizontal define o instante e a altura define a nota; as linhas desenhadas podem tocar juntas.
- **Tocar / Parar** controla a execução. O botão **Loop** alterna repetição contínua ou uma execução só.
- Ajuste **BPM** (60–180) e a duração-base (4, 8, 12 ou 16 segundos). O BPM altera a velocidade e a duração real do ciclo.
- **Desfazer** remove o traço mais recente; **Limpar** remove todos os traços.

A composição fica apenas na memória da página e não é enviada para nenhum lugar; recarregar a página limpa o desenho.
