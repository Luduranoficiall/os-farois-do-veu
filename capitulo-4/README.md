# Capítulo 4: Eclipse sobre o Farol Primeiro

Capítulo final da saga Os Faróis do Véu, da Luduranoficiall. Jogo de ação em terceira pessoa para navegador, construído com Three.js e personagens humanos da biblioteca Microsoft Rocketbox (licença MIT, arquivo de licença em assets/).

## História

A frota da resistência ataca o Farol Primeiro, a estação-mãe de todos os faróis, durante o eclipse. Kael rompe a guarda de elite de Sareth no convés e o enfrenta no duelo final, em duas fases. Vencido Sareth, Kael recusa o poder do Núcleo Aurora unido: parte o artefato no reator e espalha a energia dele por todos os faróis da rede, que voltam a brilhar sem dono e sem pedágio. Fim da saga.

## Como jogar

Abra o index.html num servidor local ou hospedado (os módulos e modelos precisam de http, não abrem por file://). Computador: WASD anda, arrastar o mouse gira a câmera, clique ou J ataca, K ou Shift defende, Q e E giram a câmera. Celular: manete virtual anda, botões ATACAR e DEFESA na tela.

## Estrutura da fase

Convés da estação-mãe sob o eclipse, com a torre do farol ao fundo, feixe de luz girando, consoles acesos e trilhos de luz no chão. Três ondas da guarda de elite (4, 5 e 5 inimigos), as mais fortes da saga, e o duelo final contra Sareth Voss (640 de vida, segunda fase com a lâmina sobrecarregada). A tela de vitória traz o fechamento completo da saga. Botão de WhatsApp da Luduranoficiall em pílula no topo da tela.

## Arquivos

- index.html: jogo completo (motor compartilhado da saga, configuração própria do capítulo).
- lib/: Three.js e carregador GLTF locais.
- assets/: modelos dos personagens e texturas fotográficas CC0 (Poly Haven e ambientCG, via projeto Rota Cinza).
- captura-abertura.png, captura-combate.png, captura-vitoria.png: provas do teste local (celular 390x844); versões -desktop nas mesmas capturas em 1280x800.

## Estado

Pronto e testado localmente, sem erros de console. Ainda não publicado: falta a vitrine decidir a hospedagem junto com os demais capítulos.
