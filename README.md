# Vértice MMA

[Jogar no navegador](https://happydip.github.io/vertice-mma/)

Jogo de MMA 3D para navegador com WebGL. Escolha **Computador** para teclado ou controle, ou **Celular** para jogar por toque. Para mudar, use **Trocar dispositivo** no menu.

## Impactos e quedas

A reação depende do lado, do tipo e da força do golpe. Ganchos giram a cabeça e uppercuts levantam o queixo. Chutes baixos deslocam a perna da frente. Golpes nas costelas fazem o lutador se curvar para o lado atingido. As costelas usam a barra do tronco, e a coxa usa a das pernas.

Quando a guarda quebra, os braços se abrem. Um knockdown pode levar o lutador ao joelho ou ao chão, com retorno à base. Em caso de nocaute ou nocaute técnico, ele permanece caído.

## Estamina e guarda

Com pouca estamina, os golpes ficam mais lentos e bloquear o mesmo ataque custa mais fôlego. Se o bloqueio esgotar a barra, a guarda quebra e o lutador fica sem poder bloquear por 0,72 segundo. Aproveite esse intervalo para encaixar o próximo golpe.

Após a pausa de recuperação de cada ação, as guardas alta e baixa multiplicam a recuperação por 1,5. O aviso **FÔLEGO ×1,5** indica quando o bônus está ativo. Se o tronco estiver machucado, a recuperação diminui com ou sem guarda.

| Saúde do tronco | Sem guarda | Com guarda |
|---|---|---|
| 100% | 20 pontos/s | 30 pontos/s |
| 50% | 14 pontos/s | 21 pontos/s |
| 10% | 9,2 pontos/s | 13,8 pontos/s |

Para sentir a diferença no treino, desative a estamina infinita.

## Celular

Ao escolher **Celular**, o jogo tenta abrir em tela cheia na horizontal. Para entrar ou sair, use **Tela cheia** no menu ou o ícone de quatro cantos ao lado da pausa. Se o navegador não oferecer essa função, a arena ocupa a área disponível. Gire o telefone para jogar na horizontal.

- Arraste o direcional circular para se mover, inclusive na diagonal. Deslize até uma guarda, Upper ou Cruzado para manter a direção. Também dá para usar vários dedos ao mesmo tempo.
- Os quatro botões à direita dão socos e chutes. **E** indica o lado esquerdo e **D** o direito.
- Segure **Guarda baixa** para proteger o tronco e as pernas. Com ela, os socos atingem o tronco.
- Segure **Guarda alta** para proteger a cabeça. Os chutes atingem as pernas por padrão e o tronco com a guarda alta.
- Quando um lutador usa o modo Celular, os dois lutam em pé, sem chute alto, clinch, quedas de luta agarrada ou golpes no chão. Assistir pelo celular não muda as regras de outros jogadores.

Para entrar no mesmo lobby após uma atualização, todos devem recarregar o jogo.

## Dois jogadores no mesmo computador

Abra **2 jogadores locais**. A mesma câmera acompanha a dupla e o jogo funciona offline. Escolha um teclado compartilhado, um teclado para P1 e controle para P2 ou dois controles. Pressione um botão em cada controle para o navegador detectá-lo. Use Esc ou Menu para pausar. Em **Trocar dispositivos** você pode mudar de opção sem reiniciar o combate.

| Teclado compartilhado | P1 azul | P2 vermelho |
|---|---|---|
| Mover | WASD | Setas |
| Socos e chutes | F G e V B | J K e N M |
| Guardas alta e baixa | X e Z + X | P e O + P |
| LB, RB, LT, RT | Q E Z X | U I O P |
| Analógico direito, esquerda, direita, cima e baixo | R T 1 2 | H L 8 9 |
| Troca de base e provocação | 3 e 4 | 0 e 7 |
| Clinch | F + V | J + N |
| Queda em uma perna | Z + F + V | O + J + N |

O teclado compartilhado tem teclas fixas. Alguns teclados limitam o número de teclas simultâneas. No modo com um teclado e um controle, P1 usa o teclado clássico ou o completo com F2.

## Multiplayer

1. Selecione **Multiplayer**, digite um apelido e escolha **Criar servidor**. O nome da sala é opcional.
2. Seus amigos abrem o mesmo jogo e escolhem **Entrar** ao lado da sala. Se a sala acabou de ser criada, use **Atualizar**.
3. Clique em **Desafiar** ao lado de alguém livre. A outra pessoa tem 30 segundos para aceitar. O desafiante joga de azul e controla a continuação do duelo.
4. Clique em **Assistir** ao lado de uma luta. Esc volta ao lobby. Os espectadores recebem o estado da luta sem controlar os atletas. Para deixar um duelo, use a pausa e escolha **Voltar ao lobby**.

Cada sala tem dez vagas, incluindo o anfitrião e os espectadores. Várias duplas podem lutar ao mesmo tempo. Se o anfitrião sair, o participante mais antigo que ficou na sala tenta reassumir o servidor. O jogo reserva as vagas durante a reconexão. As lutas de quem saiu terminam. As demais podem continuar após uma breve interrupção. A sala desaparece quando todos saem.

A lista suporta seis servidores públicos simultâneos nesta versão. Apelidos e nomes de sala são públicos e não têm autenticação. Evite dados pessoais. A página é entregue pelo GitHub Pages. O lobby roda no navegador do anfitrião e cada duelo no do desafiante. A descoberta e a conexão direta usam [PeerJS](https://peerjs.com/) 1.5.5, WebRTC e STUN do Google. Participantes podem ver endereços de rede. Redes restritas, suspensão de abas, quedas simultâneas ou indisponibilidade da sinalização podem impedir a conexão ou a troca de anfitrião. Não há servidor TURN dedicado.

## Comandos

Abra **Controles** no menu ou na pausa e use as setas ou LB e RB para percorrer o guia. No Xbox, L e R são os analógicos e R3 é o clique no direito.

| Em pé | Gamepad padrão |
|---|---|
| Socos e chutes | X ou Y e A ou B |
| Tronco | LT com o golpe |
| Gancho ou overhand | LB e toque ou segure X ou Y |
| Uppercut | RB + X ou Y |
| Chute alto | LB + A ou B |
| Guarda alta ou finta | RT |
| Guarda baixa e defesa de queda | LT + RT |
| Segurar chute | Ative a defesa baixa no impacto |
| Movimento de cabeça, troca de base e provocação | R, R3 e direcional |
| Passos curto, longo, pivô e esquiva | Toque L, LB + segure L, LB + R e LB + toque L |
| Clinch | X + A |
| Single leg ou double leg | LT + X + A ou LT + Y + B. Segure A ou B para a versão forte |

No clinch, use A ou B para joelhos, LB para mirar alto, LB + X + A ou LB + Y + B para cotovelos. Com RB + X ou Y, toque para dar uppercut ou segure para avançar. RB + A ou B aplica rasteira ou projeção. LT + RB + X ou Y inicia finalização. Mantenha RT para resistir. Recue com L para sair.

No chão, L para cima levanta, à esquerda inicia finalização e à direita busca atacar por cima. R muda de posição. Use LB + R para transições avançadas ou LT + R para finalizar. RT com um analógico defende a transição. Durante os golpes por cima, quem está embaixo pode desviar com R lateral ou apoiar o braço com LB + R lateral. Por cima, use X ou Y para socos, LT para atingir o corpo, LB para ganchos e RT para cotovelos.

**Teclado clássico** usa WASD, J K L para socos, U I O para chutes, N M P para tronco, joelho e cotovelo, G H para as guardas, T para clinch, F para queda e Espaço para esquivar ou escapar. Tab ou View ajusta o treino. Esc pausa.

**F2 durante a luta** alterna para o teclado completo. J K U I representam X Y A B. Q E Z X representam LB RB LT RT. As setas controlam R, C troca a base e 1 a 4 provocam. Use WASD para L.

As posições e finalizações são simplificadas. O jogo usa uma engine própria com WebGL e Canvas, movimentos adaptados do Adobe Mixamo e animações criadas no Blender.

Fora dos duelos, pressione a tecla de apóstrofo para personalizar os controles.

## Atletas e arena

Caio Luz e Dante Reis são personagens fictícios. O jogo usa malhas articuladas e texturas de pele adaptadas de recursos CC0 do [MakeHuman](https://github.com/makehumancommunity/makehuman/blob/master/LICENSE.md) e do pacote [Skins 02 de Mindfront](https://static.makehumancommunity.org/assets/assetpacks/skins02.html). Os materiais dos calções, o cabelo e as luvas são gerados pela engine. A arquibancada envolve o octógono em 360°. A câmera projeta em profundidade a primeira fila, a imprensa e os setores superiores. As três fileiras intermediárias têm espectadores 3D animados que reagem aos golpes. Os demais espectadores fazem parte de uma textura gerada por IA. O tatame, a grade e as sombras são desenhados durante a luta.
