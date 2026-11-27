<div align="center">

# SPIDER-PUNK 2099

**MARVEL’S SPIDER-MAN REMASTERED · PC**

Port experimental do traje Punk 2099 para o Traje Avançado do Peter.

![Spider-Punk 2099 sobre um carro, com a viseira vermelha acesa](traje-em-acao.jpg)

</div>

## O projeto

Começou como um estudo de port de personagem. O modelo original passou pelo Blender para se ajustar ao esqueleto do Peter, e o traje chegou ao menu e ao mundo aberto do Remastered. Este repositório registra o processo e as capturas para retomar o trabalho no futuro.

## Como o traje entrou no jogo

- **Rig e animação.** Adaptei a malha e os pesos ao esqueleto do Peter. Revisei as pontas dos dedos e suavizei a transição entre braço e clavícula nas poses com os braços levantados.
- **Viseira.** O desenho luminoso veio no mapa do Equip_01, mas a superfície visível usa o Equip_02. Usei as coordenadas UV para levar o desenho à peça certa e separei o material emissivo do tecido.
- **Texturas.** Montei um atlas de cor de 4096 × 4096. A v6 corrige a conversão sRGB, eleva a textura inicial de 512 para 2048 pixels e usa um mapa de brilho separado no corpo.
- **Integração.** Usei Blender, ALERT e DirectXTex para preparar os arquivos do Remastered. O protótipo foi empacotado como .stage para o Overstrike.

## Galeria

| Combate em Nova York | Viseira à noite |
| :---: | :---: |
| ![Spider-Punk em combate sob a linha elevada](combate.jpg) | ![Spider-Punk no ar entre prédios, com a viseira iluminada](viseira-noturna.jpg) |

## Estado do protótipo

A v5 chegou ao jogo com o rig revisado, e os dedos responderam melhor no teste do jogador. A v6 melhorou a preparação das texturas e ainda precisa de uma comparação na mesma cena de metrô. A próxima revisão pode focar em closes, iluminação forte e poses extremas durante o balanço.

## Créditos

Projeto de fã para estudo. Modelo de origem publicado por **YE YE** no Sketchfab, onde os direitos são atribuídos a Disney, Marvel Games e NetEase. O repositório contém a documentação e capturas do projeto. A redistribuição do modelo, das texturas e do pacote .stage depende da autorização dos titulares.

[Modelo de origem no Sketchfab](https://sketchfab.com/3d-models/spider-man-punk-2099-adcb949da04742419765158f91d73a1c) · [ALERT](https://github.com/Tkachov/ALERT) · [DirectXTex](https://github.com/microsoft/DirectXTex) · [Overstrike](https://github.com/Tkachov/Overstrike)

