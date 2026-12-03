# Resultados: detecção de balões

Todos os experimentos são medidos no **mesmo conjunto de teste**, que nunca é usado em treino.

Os números de cada experimento vêm da **validação**. O teste é aberto uma única vez, no fim (ver `plano.md`).

| # | Experimento | Treino | Precisão | Recall | mAP@0,5 | mAP@[0,5:0,95] | Tempo/página (local) | Memória | Data |
|---|---|---|---|---|---|---|---|---|---|
| 1 | PaddleOCR (detector) | nenhum, pesos prontos | | | | | | | |
| 2 | FCENet | nenhum, pesos prontos | | | | | | | |
| 3 | PaddleOCR (detector) | fine-tuning | | | | | | | |
| 4 | FCENet | fine-tuning | | | | | | | |
| 5 | YOLO nano | fine-tuning | | | | | | | |

As métricas também são reportadas por classe (`balao`, `fora_balao`, `sfx`) e por domínio (HQ, manhwa, mangá), com intervalo por bootstrap.

## Regras para a comparação ser justa
- **Treino e teste separados:** as páginas de teste nunca entram no fine-tuning, senão o resultado é inflado (vazamento).
- **Mesmos dados de treino** para os experimentos 3, 4 e 5.
- **Teste com dois grupos:** páginas do mesmo mangá usado no treino e páginas de um mangá que nenhum modelo viu.
- Anotar a versão de cada modelo, os hiperparâmetros e quanto tempo o treino levou.

## Ambiente do experimento 1 (Colab, CPU)
- `paddlepaddle==3.2.2`, `paddleocr` (3.x), modelo `PP-OCRv5_mobile_det`.
- PaddlePaddle 3.3.x quebra a inferência em CPU (bug do oneDNN: `ConvertPirAttribute2RuntimeAttribute not support`); a 3.2.2 é a última versão sem o bug. Ref.: https://github.com/PaddlePaddle/Paddle/issues/77340
- `PP-OCRv6_medium_det` não carregou com `paddlepaddle==3.0.0` (erro de atributo `strides`), por ser um modelo salvo em versão mais nova.
- Desligar o oneDNN (`enable_mkldnn=False`) evita o bug, mas há relatos de inferência 3 a 6 vezes mais lenta.

## Experimento 1: observações visuais (KSTM, manhwa, inglês, 8 páginas, antes da anotação)
- **Falas em inglês (p. 1, 2, 3, 10):** todas as linhas detectadas, inclusive fonte estilizada (p. 2). Detecção por **linha**, não por balão (o balão da p. 2 virou 9 caixas): para traduzir, será preciso agrupar as linhas de cada balão.
- **Onomatopeias:** pequenas ou compactas detectadas ("우물 우물", p. 5; "터억", p. 7, numa caixa inclinada; "UGH!" e "AGH?!"). Repetidas e espalhadas, agrupamento inconsistente ("달 달 달…", p. 8). Grande e espaçada, detecção parcial ("스윽…", p. 6, 1 de 3 caracteres). Hipótese: o problema é o tamanho e o espaçamento, não o idioma.
- **Não detectado:** balão só com "!" (p. 7), que pela regra acima não entra no gabarito.
