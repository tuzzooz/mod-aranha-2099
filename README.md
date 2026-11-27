<div align="center">
  <p><sub>ESTUDO DE PORT 3D / MARVEL’S SPIDER-MAN REMASTERED</sub></p>
  <h1>SPIDER-PUNK 2099</h1>
  <p>Um traje adaptado para o Peter, do Blender às ruas de Nova York.</p>
  <p><a href="./spider-punk-2099-malha-adaptada.blend"><img src="https://img.shields.io/badge/BLENDER-ABRIR%20A%20MALHA-BF263C?style=for-the-badge&amp;labelColor=19171B" alt="Abrir a malha no Blender" /></a></p>
  <img src="./traje-em-acao.jpg" alt="Spider-Punk 2099 em movimento sobre um carro, com a viseira acesa" width="100%" />
</div>

---

## Em jogo

O Punk 2099 ocupa o espaço do Traje Avançado do Peter no Remastered para PC. A jaqueta, as tachas e o desenho vermelho da viseira dão a identidade do traje. O desafio do port foi manter esses detalhes nas poses e na iluminação do jogo.

<div align="center">
  <img src="./cutscene-metro.jpg" alt="Spider-Punk 2099 no metrô, ao lado de um passageiro lendo o Clarim Diário" width="100%" />
  <p><sub><strong>Cutscene no metrô</strong></sub></p>
</div>

<table>
  <tr>
    <td width="50%" align="center">
      <img src="./combate.jpg" alt="Spider-Punk em combate sob a linha elevada" />
      <br /><sub><strong>Combate sob a linha elevada</strong></sub>
    </td>
    <td width="50%" align="center">
      <img src="./viseira-noturna.jpg" alt="Spider-Punk no ar entre prédios, com a viseira iluminada" />
      <br /><sub><strong>Viseira à noite</strong></sub>
    </td>
  </tr>
</table>

## Bancada do Blender

Vistas de estúdio da malha revisada em pose-base. A imagem frontal mostra o mapa emissivo da viseira aplicado na prévia.

| Frente | Costas |
| :---: | :---: |
| ![Vista frontal em três quartos no Blender](./spider-punk-blender-frente.png) | ![Vista traseira em três quartos no Blender](./spider-punk-blender-costas.png) |

O [arquivo para estudo](./spider-punk-2099-malha-adaptada.blend) inclui **44.472 vértices, duas camadas UV e os grupos de pesos revisados**. É um export da malha, sem esqueleto, texturas ou materiais. Para animar, vincule um rig compatível localmente.

## Anatomia do port

| Parte | O que foi feito |
| :--- | :--- |
| **Rig** | Adaptei os pesos ao esqueleto do Peter, corrigi a orientação das pontas dos dedos e suavizei a transição entre braço e clavícula com os braços levantados. |
| **Viseira** | O desenho emissivo estava no mapa do `Equip_01`, enquanto a superfície visível usava o `Equip_02`. Usei as UVs da viseira para reaproveitar o desenho original e dei à peça um material emissivo próprio. |
| **Texturas** | Montei um atlas de cor de 4096 × 4096. A v6 corrige a conversão sRGB, sobe de 512 para 2048 pixels o atlas disponível antes do streaming em alta resolução e dedica um mapa de brilho ao corpo. |
| **Integração** | Usei Blender, ALERT e DirectXTex para preparar o protótipo e empacotá-lo como `.stage` para o Overstrike. |

## Estado do protótipo

A v5 chegou ao jogo com o rig revisado, e os dedos responderam melhor no teste do jogador. A v6 revisou os materiais e o carregamento de texturas. Ainda falta comparar a mesma cena do metrô e conferir o acabamento em closes, sob luz forte e em poses extremas durante o balanço.

## Créditos

Projeto de fã para estudo. O modelo de origem foi publicado por **YE YE** no Sketchfab. A ficha exibe **CC Attribution** e atribui os direitos a Disney, Marvel Games e NetEase. O export documenta a adaptação da malha e dos pesos, sem conceder uma licença adicional sobre o modelo de terceiros.

[Modelo de origem](https://sketchfab.com/3d-models/spider-man-punk-2099-adcb949da04742419765158f91d73a1c) · [ALERT](https://github.com/Tkachov/ALERT) · [DirectXTex](https://github.com/microsoft/DirectXTex) · [Overstrike](https://github.com/Tkachov/Overstrike)
