# Plumas de chaminés: detecção, segmentação e comparação com o vento

O pipeline detecta e segmenta plumas de chaminés em vídeo, mede a forma e o movimento de cada pluma ao longo do tempo e compara o lado para onde ela vai com o vento do ERA5.

Tudo está em um notebook, com explicações em cada etapa.
[Colab](https://colab.research.google.com/drive/1djn0Ef-c-8qc8cwMo_1CSxbP5FODzQbC?authuser=1#scrollTo=4DIjpwZtwiGQ)

## Como rodar

1. Abra o notebook no Google Colab, com GPU (T4).
2. Na célula `CONFIG_AMBIENTE`, deixe `usar_drive = True`. Os dados e resultados ficam em `MyDrive/plumas-chamine`.
3. Para o ERA5, crie no Colab o segredo `CDSAPI_KEY` com a chave do [Copernicus CDS](https://cds.climate.copernicus.eu/).
4. Use *Executar tudo*. Etapas cujas saídas já existem são puladas (⛔/⏭), e cada saída tem sufixo de versão (`_v1`, `_v2`).

A seção *Testes das funções puras* roda 35 testes de propriedades (Hypothesis) sem rede, GPU nem dados.

## Pipeline

| Etapa | O que faz |
|---|---|
| 1–2 | Definição da pluma; download do RISE e do IJmond, metadados e manifesto SHA-256 |
| 4–5 | Conversão COCO → YOLO; divisão por grupo (vista e dia), sem quase-duplicatas entre conjuntos |
| 7 | Detector YOLO26s treinado no IJmond |
| 8 | Máscaras com SAM 2.1 a partir das caixas; atributos por quadro (área, centróide, inclinação) |
| 9 | Séries temporais e fluxo óptico (DIS) dentro da máscara |
| 10 | Vento do ERA5 (10 m e 100 m) projetado na direção lateral da câmera; teste de sinal |
| 6 | Super-resolução (braços A a D) |
| Piloto | Vídeo real de um flare da Revap (19/07/2021) |

## Resultados principais

- **Segmentação (IJmond, teste_1):** IoU médio de 0,80 com as caixas de referência e de 0,46 com as caixas do YOLO. A detecção é o gargalo.
- **Piloto da Revap, v1 (pipeline congelado):** o YOLO achou pluma em 22 de 194 quadros, só no plano aberto. Treinado com plumas pequenas, ele não reconhece plumas que ocupam meio quadro.
- **Piloto, v2 (desenvolvimento):** a segmentação passa a ser feita pelo contraste com o céu, a partir do topo da chama, sem detector. Resultado: pluma em 170 de 194 quadros. No evento 1 a pluma vai para a esquerda (−30° a −43° nos zooms), como prevê o ERA5. No evento 2 ela sobe quase na vertical e o voto discorda. Placar: 1 de 2 votos para a inclinação e 1 de 2 para o fluxo.
- **Fluxo óptico:** o Farnebäck devolvia ≈ 0 dentro da fumaça, que tem pouca textura. O DIS corrige isso, e um teste com deslocamento conhecido confere o resultado.

## Limites

- O piloto é um único vídeo com dois eventos: um estudo de caso, sem poder estatístico.
- Os parâmetros da v2 foram escolhidos olhando o vídeo da Revap, então ele deixou de ser um teste independente.
- A posição da câmera não é conhecida (azimute 100° ± 35°). No evento 1 o sinal do vento lateral muda dentro desse intervalo.
- Os quadros do RISE não têm caixas anotadas, então não há precisão nem recall do detector nesse conjunto.

## Dados e licenças

- [RISE](https://github.com/CMU-CREATE-Lab/deep-smoke-machine) (CMU CREATE Lab): CC0.
- [IJmond](https://doi.org/10.21942/uva.31847188) (Universidade de Amsterdã): CC BY 4.0.
- Vento local: estação KAGC, via [Iowa Environmental Mesonet](https://mesonet.agron.iastate.edu/).
- [ERA5](https://cds.climate.copernicus.eu/) (Copernicus/ECMWF): licença Copernicus.

Os dados não estão no repositório. O notebook baixa os conjuntos públicos para o Drive.

## Link do vídeo de explicação do modelo
- [Vídeo do Projeto](https://youtu.be/FMCs_D5NhJk) 
