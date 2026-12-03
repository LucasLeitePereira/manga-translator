# Registro de decisões

Cada decisão: o que foi escolhido, as alternativas e o porquê.

## 2026-12-03: revisão do plano (ver `plano.md`)
- **Esteira completa antes dos experimentos de detecção:** uma versão crua de ponta a ponta mostra qual etapa é o gargalo antes de investir em treino.
- **Validação e teste separados, por obra:** as escolhas são feitas na validação, e o teste é aberto uma única vez, no fim. Olhar o teste a cada rodada ajusta o resultado ao teste.
- **Mesma régua para todos os detectores:** o Paddle e o FCENet acham linhas e o YOLO acha balões. As linhas são agrupadas em balões antes de calcular o IoU.
- **Métricas ampliadas:**
  - mAP@[0,5:0,95] além da mAP@0,5, por classe e por domínio;
  - intervalo por bootstrap, contando balões em vez de páginas;
  - tempo e memória medidos na máquina local.
- **Gabarito em dois níveis:** a caixa do balão e o texto transcrito, para medir também o OCR e a esteira inteira.
- **Gabarito atual:** 30 páginas, sendo 10 de HQ (duas histórias), 10 de manhwa e 10 de mangá.

## 2026-12-01: começar com inglês → português
- **Alternativas:** japonês ou coreano direto.
- **Por quê:** consigo avaliar a tradução sozinho, e OCR de texto latino é mais simples. Para o japonês, depois, troca-se só o OCR (manga-ocr).

## 2026-12-01: comparar detectores antes de OCRs
- **Por quê:** no estudo COMICS Text+, a escolha do detector pesou mais no resultado final que a do reconhecedor.
- **Candidatos:** detector do PaddleOCR (pronto), YOLO com fine-tuning (balão inteiro), FCENet (referência).

## 2026-12-01: gabarito próprio
- 10 a 20 páginas variadas: balão limpo, grito, narração, efeito sonoro, balão sobre o desenho.
- Para os detectores, o gabarito é a caixa de cada balão (anotada no Label Studio ou Roboflow).
- Para o OCR, o texto de cada balão digitado à mão.

## Riscos
- Fonte estilizada e caixa alta podem derrubar OCR genérico. Plano: medir a taxa de erro por caractere; se for alta, fine-tuning do OCR com dados do COMICS Text+ (conferir a licença) e dados sintéticos com fontes de quadrinhos.

## 2026-12-01: os três detectores da comparação
- **Escolhidos:** detector do PaddleOCR, YOLO com fine-tuning e FCENet.
- **Papel de cada um:** Paddle é a linha de base genérica e sem treino (mede se o treino vale a pena e compara linha contra balão inteiro); YOLO é o modelo treinado em balões; FCENet é a referência do melhor resultado publicado em quadrinhos.
- **Descartado:** comic-text-detector, para manter uma linha de base genérica.

## Etapa 1: detecção de balões, meta e hipóteses

**Meta:** escolher, com números, o detector de balões da esteira.

**Pronto quando:**
- os três detectores rodaram no mesmo gabarito (10 a 20 páginas variadas, com as caixas dos balões anotadas);
- cada um tem precisão, recall e mAP com IoU ≥ 0,5, além do tempo por página na CPU;
- a escolha está escrita aqui, com o motivo.

**Hipóteses (escritas antes do teste):**
1. **FCENet** deve ser o mais preciso, por ter sido o melhor detector em quadrinhos no COMICS Text+. Ponto de atenção: aquele estudo usou quadrinhos americanos antigos, e não mangá; pode cair com balões de mangá e texto sobre o desenho.
2. **YOLO com fine-tuning** pode ganhar no mangá específico em que foi treinado, por detectar o balão inteiro. Risco: piorar em mangás com outro estilo de desenho.
3. **PaddleOCR (detector)** deve ficar abaixo dos dois, por ser genérico e achar linha por linha. Serve de linha de base: se o YOLO não ganhar dele com folga, o treino não compensou.

**Testes de generalização:** incluir no gabarito páginas de um mangá que o YOLO não viu no treino.

## 2026-12-01: três classes de texto na anotação
- **`balao`**: fala dentro de balão.
- **`fora_balao`**: texto solto na página (narração, pensamento sem balão).
- **`sfx`**: onomatopeia.
- **Por quê:** num teste visual com o detector do PaddleOCR, uma onomatopeia coreana grande, desenhada à mão e atravessando a borda do quadro ("스윽…") foi detectada só em parte (um caractere de três). Onomatopeia é bem mais difícil que texto de balão; misturada com a narração, derrubaria a nota da classe e esconderia o desempenho real em cada tipo.
- **Consequência:** as métricas são calculadas por classe. A decisão de traduzir ou não cada classe fica para depois, sem precisar anotar de novo.
- Essa página entra no conjunto de teste como caso difícil.

## 2026-12-01: coleta de páginas
- **Regra:** 10 páginas de cada obra lida (mangá, manhwa ou HQ).
- **Divisão por obra:** treino e teste separados por obra, e não por página. Páginas da mesma obra são muito parecidas (mesmo desenhista, mesma fonte); se ficarem nos dois lados, o teste mede memória do estilo, e não generalização.
- **Teste:** cerca de 30 páginas (3 obras, uma de cada tipo, se possível), nunca usadas em treino.
- **Manhwa (webtoon):** é uma tira vertical contínua; cortar em pedaços de tamanho parecido com uma página e registrar a regra de corte.
- Anotar em uma planilha: obra, tipo, idioma, página e se é treino ou teste.

## 2026-12-01: regras de anotação para casos de borda
- **Balão só com pontuação** ("!", "?", "..."): não anotar. Não há o que traduzir, e o detector não deve ser punido por ignorá-lo.
- **Balão cortado na borda da imagem:** anotar só se houver texto visível dentro da imagem.
- **Texto do cenário** (marca de roupa, placa, rótulo, tela de celular desenhada): não anotar. Faz parte do desenho e não é traduzido; anotar puniria o recall do detector por algo que a esteira não usa. Exemplo: "MAKE IT SMALL" na roupa da p. 5 do KSTM, não detectado pelo Paddle.
