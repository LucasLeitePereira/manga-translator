# Plano do projeto

A ideia central: ter cedo uma versão completa que funciona, mesmo crua, e melhorar só onde os números mostrarem que vale a pena. A estrutura segue o ciclo de um projeto de ML: definir o problema, preparar os dados, desenvolver o modelo, pôr em uso e acompanhar.

## Etapa 0: definir o problema
- **Objetivo:** ler em português um capítulo em inglês aberto no navegador, com poucos segundos por página.
- **Restrições:** roda local, com 8 GB de RAM e uma MX110 de 2 GB. O treino pode ser no Colab.
- **Metas, escritas antes de começar:**
  - *Qualidade:* por exemplo, 90% dos balões traduzidos de forma legível.
  - *Custo:* por exemplo, menos de 5 s por página e menos de 1,5 GB de memória na GPU.
- **Fora do escopo por enquanto:** japonês, inpainting e tradução de onomatopeias.

## Etapa 1: dados e gabarito
1. Organizar o Drive em pastas fixas e criar o `paginas.csv` (arquivo, domínio, obra, conjunto).
2. Dividir por obra em **validação**, usada para fazer escolhas, e **teste**, aberto só no fim. Ter pelo menos uma obra de cada domínio no teste.
3. Escrever um guia de anotação curto antes de anotar. As regras de casos de borda estão em `decisoes.md`.
4. Anotar em dois níveis: a caixa de cada balão e o texto transcrito. A mesma anotação serve ao detector, ao OCR e à tradução.
5. Conferir a consistência: anotar de novo 3 páginas uma semana depois e comparar.

## Etapa 2: a versão completa mais simples (linha de base)
1. Montar a esteira sem treinar nada:
   - detector do PaddleOCR;
   - uma regra para juntar as linhas de um mesmo balão;
   - um OCR pronto;
   - Opus-MT para a tradução;
   - caixa branca com o texto traduzido.
2. Medir na validação:
   - **cada etapa isolada:**
     - a mAP da detecção;
     - o CER do OCR em recortes do gabarito;
     - uma nota de 1 a 5 para cerca de 50 traduções;
   - **a esteira inteira:** o CER do texto final de cada balão e uma nota para cada página;
   - **o custo:** o tempo e a memória na máquina local.

## Etapa 3: análise de erros
- Separar os 30 a 50 piores balões e classificar o motivo de cada um: não detectado, cortado, erro de OCR, tradução sem contexto ou ordem de leitura errada.
- Atacar primeiro o motivo mais frequente.

## Etapa 4: melhorar uma coisa de cada vez
A ordem depende da Etapa 3.
- **Detector:** comparar Paddle, FCENet e YOLO nano com a mesma régua.
  - As linhas do Paddle e do FCENet são agrupadas em balões antes de medir.
  - Métricas: mAP@0,5 e mAP@[0,5:0,95], por classe e por domínio, com intervalo por bootstrap.
  - Para o YOLO: ajuste fino, aumento de dados sem espelhar a imagem e, se faltarem dados, Manga109.
- **OCR:** comparar os OCRs prontos em recortes de balão. Se todos forem mal, fazer o ajuste fino do TrOCR com recortes reais e textos sintéticos.
- **Tradução:** traduzir com o contexto dos balões anteriores, na ordem de leitura, e comparar o Opus-MT com o NLLB pequeno.
- **Regras para todas as frentes:**
  - mudar uma variável por vez;
  - escolher pela validação;
  - registrar versão, parâmetros e resultado em `resultados.md`.

## Etapa 5: caber na máquina
- Exportar para ONNX e testar a versão em int8.
- Medir na máquina local:
  - o tempo e a memória de cada etapa;
  - quanto a mAP e o CER caem com a quantização.

## Etapa 6: produto
- Uma API local (FastAPI) que recebe uma imagem e devolve os balões traduzidos.
- Uma extensão do navegador que desenha a tradução por cima da página.
- Quando o modelo tiver pouca confiança num balão, mostrar o original com um aviso, em vez de uma tradução ruim.

## Etapa 7: avaliação final e uso real
- Abrir o teste uma única vez e registrar os números finais por domínio.
- Guardar as páginas em que o tradutor falhar no uso real. Elas viram dados novos e mostram quando o estilo das obras mudou.

## Etapa 8: depois
- Japonês, trocando o OCR pelo manga-ocr.
- Inpainting.
- Tradução de onomatopeias.

## Siglas
- **API:** interface por onde a extensão pede a tradução ao programa em Python.
- **CER:** taxa de erro por caractere do OCR.
- **GPU:** placa de vídeo.
- **int8:** números do modelo guardados em 8 bits; o modelo fica menor e mais rápido.
- **IoU:** área em comum de duas caixas dividida pela área total que elas cobrem.
- **mAP:** média, entre as classes, da área sob a curva de precisão × recall.
- **ML:** aprendizado de máquina.
- **NLLB:** modelo de tradução da Meta.
- **OCR:** leitura do texto de uma imagem.
- **ONNX:** formato padrão para rodar modelos de forma otimizada.
- **RAM:** memória do computador.
- **TrOCR:** OCR baseado em transformer.
- **YOLO:** família de detectores rápidos.
