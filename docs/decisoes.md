# Registro de decisões

Cada decisão: o que foi escolhido, as alternativas e o porquê.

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
