# Vértice MMA

[Jogar no navegador](https://happydip.github.io/vertice-mma/)

Protótipo de MMA 3D com câmera dinâmica, treino livre, luta contra a CPU e duelos online entre dois jogadores. Use um navegador de computador com WebGL, teclado ou gamepad.

## Multiplayer

1. No menu principal, selecione **Multiplayer** e **Criar sala**. Envie o convite em uma conversa privada e mantenha a aba aberta.
2. Quem recebe o link deve abri-lo, clicar em **Entrar na sala**, copiar a resposta e enviá-la de volta. Também é possível colar o link no campo de convite do jogo.
3. O anfitrião cola a resposta e clica em **Confirmar e lutar**.

O anfitrião joga de azul à esquerda. O convidado joga de vermelho à direita. O anfitrião controla o início do próximo round, a retomada e a revanche. Se a sala fechar, gere um novo convite.

O GitHub Pages entrega o jogo. A simulação roda no navegador do anfitrião. Os dois navegadores trocam comandos e estado da partida por WebRTC. A descoberta de conexão usa STUN do Google. O convite e a resposta podem conter endereços de rede. Compartilhe os códigos apenas com seu adversário. A conexão direta pode falhar em redes restritas, pois não há retransmissão TURN.

## Controles padrão

| Ação | Teclado |
|---|---|
| Mover | W A S D |
| Jab, direto e gancho | J K L |
| Chutes baixo, médio e alto | U I O |
| Jab no corpo, joelho e cotovelo | N M P |
| Guardas alta e baixa | G H |
| Esquivar ou escapar | Espaço |
| Clinch e queda | T F |
| Abrir ajustes do treino | Tab |
| Pausar | Esc |

No chão, golpeie com J ou K por cima e use Espaço para levantar. Por baixo, use G para bloquear e toque repetidamente em Espaço para escapar. Fora do duelo, pressione a tecla de apóstrofo para mudar os controles.

## Tecnologia

Engine própria com JavaScript, WebGL e Canvas. Os personagens usam movimentos adaptados do Adobe Mixamo. O jogo está contido em index.html.
