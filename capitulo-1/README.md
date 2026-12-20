# Os Faróis do Véu — Capítulo 1: O Despertar no Farol Sete

Primeiro capítulo jogável da saga de ação espacial original da Luduranoficiall.
Kael Varen, último guardião da Ordem do Véu, acorda da criogenia na estação
Farol Sete, atravessa o hangar contra os Catadores do Vazio em três ondas,
enfrenta Brannock, o Ferrão, protege a Casca do Núcleo Aurora e reativa o farol,
o primeiro aceso em quarenta anos. O sinal acorda a Legião do Eclipse, Kael foge
numa cápsula danificada e a cápsula cai em direção a Vesskar, rumo a Porto
Fendido: a tela de vitória fecha exatamente onde o Capítulo 2 começa.

Nomes e história seguem o arco oficial da saga em `../ARCO-DA-SAGA.md`.
Universo, nomes, personagens e história são 100% originais da Luduranoficiall.
Nenhum elemento protegido de qualquer franquia é usado.

## Como rodar

O jogo é um `index.html` único com Three.js local (pasta `vendor/`), sem build e sem CDN.

Forma recomendada (servidor local, evita restrições de arquivo do navegador):

    cd capitulo-1
    python3 -m http.server 8077
    # abrir http://localhost:8077 no navegador

Também abre por `file://` no Chrome/Chromium (foi assim nos testes automatizados).

## Controles

Computador:
- WASD: andar (relativo à câmera)
- Mouse: gira a câmera (clique no jogo ativa o pointer lock)
- Clique esquerdo ou J: atacar com a lâmina de fulgor
- Segurar botão direito ou K: defender (bloqueio reduz 80% do dano)
- Espaço: esquiva rápida com invencibilidade breve

Celular:
- Joystick virtual (canto inferior esquerdo): andar
- Botões ATACAR, DEFENDER e ESQUIVA (canto inferior direito, sem sobreposição)
- Arrastar o dedo no lado direito da tela: girar a câmera

A fase se ensina: a tela inicial traz a história e o objetivo; durante o jogo,
uma pílula no topo mostra o objetivo atual e dicas curtas aparecem no contexto
(primeiro inimigo, primeiro golpe inimigo, farol livre).

## Arquitetura

- `index.html`: jogo completo (cena, HUD, entrada, combate, IA, ondas, telas).
  Three.js em modo global (build local em `vendor/three.min.js` +
  `vendor/GLTFLoader.js`), sem dependências externas em tempo de execução.
- Personagens: modelo humano Microsoft Rocketbox (licença MIT, ver
  `assets/heroi-rodada4-LICENSE-Microsoft-Rocketbox-MIT.md`), com animações
  idle/walk/run do próprio GLB. O golpe e a defesa são poses aplicadas sobre os
  ossos do braço direito/esquerdo por cima do mixer, porque o pacote Rocketbox
  não traz animação de ataque.
- Variantes visuais por repintura do atlas do GLB (`trabalho/pintar_saga.py`):
  `assets/guardiao.glb` (túnica azul-carvão com capuz e cinto de couro),
  `assets/saqueador.glb` (ferrugem e ocre gastos), `assets/chefe.glb`
  (carmesim quase negro, escala 1,17). O script reaproveita os mapas de região
  (idmap/labels/heightmap) calculados no projeto Cidade Noir 1935 e só troca as
  imagens `m006_body_color` e `m006_head_color` dentro do GLB. Regra da casa:
  material com roughnessMap mantém `roughness = 1` (nada de roughness fixo).
- Lâminas de energia: geometria simples com material aditivo presa ao osso da
  mão direita (`Bip01 R Hand`; atenção: o GLTFLoader desta versão do Three
  troca espaços por sublinhados nos nomes, por isso a busca de ossos normaliza
  os nomes). Ciano para o herói, laranja para os saqueadores, vermelha e maior
  para o chefe. Luz pontual acompanha a lâmina do herói e a do chefe.
- Cenário: hangar noturno com texturas fotográficas CC0 do Poly Haven
  (`metal_plate` no piso, `rusty_metal_04` nas paredes e nos caixotes), névoa,
  poeira no ar, vigas, pilares e luz dramática com sombras de um spot principal.
- Combate: ataque com janela de acerto e arco frontal; inimigos com máquina de
  estados (perseguir, erguer a lâmina com tempo de reação, golpear, recuperar),
  separação entre inimigos e colisão com obstáculos e paredes. Ondas de 2, 3 e 3
  saqueadores (42 de vida, 8 de dano) e o chefe Brannock, o Ferrão (170 de
  vida, 14 de dano). Bloqueio do jogador reduz o dano a 20%.
- Farol: inativo até o chefe cair; então acende o feixe, e entrar no círculo do
  farol encerra o capítulo com vitória. Derrota mostra a tela de queda com
  botão de tentar de novo.
- HUD: vida do herói (topo esquerdo), onda atual, barra do chefe (topo centro),
  objetivo atual, dicas contextuais e a pílula do WhatsApp da Luduran no topo
  (`top:12px`, canto direito), padrão dos projetos novos.

## Testes

Automatizados com Puppeteer (Chromium headless, SwiftShader), desktop
1280x800 e celular 390x844 com toque:

    node trabalho/teste.js

Resultado da última rodada (20/12/2026): zero erros de console e de página nas
duas plataformas. Capturas em `capturas/`:
`desktop-01-tela-inicial.png`, `desktop-02-abertura.png`,
`desktop-03-combate.png`, `desktop-04-chefe.png`, `desktop-05-vitoria.png`,
`mobile-01-tela-inicial.png`, `mobile-02-jogo.png`.

Ganchos de teste na página: `window.__game` expõe o estado, `forcarBoss()`,
`forcarVitoria()`, `ferirChefe()` e `setCam()`; os parâmetros `?teste=combate`,
`?teste=boss` e `?teste=vitoria` e `?touch=1` ajustam a partida para as fotos.

Observação honesta de desempenho: no Chromium headless por software
(SwiftShader) os timers da página ficam lentos (um `setTimeout` de 600 ms
chegou a disparar em ~1,9 s), por isso a tela de fim de jogo aparece de forma
imediata, sem espera. Em aparelho real com GPU o jogo roda com folga; a prova
em celular físico ainda não foi feita.

## Créditos e licenças

- Modelo humano: Microsoft Rocketbox (MIT), arquivo de licença em `assets/`.
- Texturas do cenário: Poly Haven (CC0), `metal_plate` e `rusty_metal_04`.
- Three.js: licença MIT (build local em `vendor/`).

## Estado e próximos passos

Capítulo pronto e testado localmente, NÃO publicado (sem deploy, sem
repositório e sem entrada no site ainda, conforme a tarefa). Para publicar
falta: decisão do Lucas sobre a vitrine, criar o repositório do jogo, subir o
capítulo, ligar os cards nas 3 línguas do site (PT/EN/ES) e atualizar o Robi.
A pasta `trabalho/` guarda o material de produção (máscaras, scripts e testes)
e não é necessária para rodar o jogo.
