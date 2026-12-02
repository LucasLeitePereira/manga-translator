# manga-translator

Tradutor de mangá e quadrinhos que roda no próprio computador: detecta os balões numa página, lê o texto, traduz e escreve a tradução por cima.

> Projeto de estudo em andamento. Primeira versão: **inglês → português**. Japonês depois.

## Esteira

1. **Detecção**: encontrar os balões e as caixas de texto na página
2. **OCR**: ler o texto de cada balão
3. **Tradução**: inglês → português
4. **Renderização**: escrever a tradução por cima do balão
5. **Uso**: API local em Python + extensão do navegador

Restrição de hardware: deve rodar em um notebook com 8 GB de RAM e GPU de 2 GB. Treino no Google Colab.

## Etapa atual: comparar detectores

| Detector | Tipo | Treino |
|---|---|---|
| PaddleOCR (detector) | Linhas de texto | Nenhum (pronto) |
| YOLO | Balão inteiro | Fine-tuning com páginas anotadas |
| FCENet | Regiões de texto | Referência: melhor detector do estudo COMICS Text+ |

Métricas: precisão, recall e mAP com IoU ≥ 0,5, além do tempo por página na CPU.

Veja [docs/decisoes.md](docs/decisoes.md) para o registro das decisões e [docs/resultados.md](docs/resultados.md) para a tabela de resultados.

## Dados

As páginas de mangá usadas no teste **não ficam no repositório** (direitos autorais). Ficam em `data/`, que está no `.gitignore`. Só as anotações e os resultados entram aqui.

## Referências

- Soykan et al., *COMICS Text+* (2022). https://arxiv.org/abs/2212.14674
- Hinami et al., *Towards Fully Automated Manga Translation* (2020). https://arxiv.org/abs/2012.14271
