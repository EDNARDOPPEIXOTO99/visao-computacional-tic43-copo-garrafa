# Visão Computacional — Capacitação Básica (Residência em TIC 43) · Copo × Garrafa

Portfólio das atividades que desenvolvi na capacitação **"Visão Computacional — Residência em TIC 43"** (Ciclo 4, Curso Básico, 60 h), promovida pelo **Instituto iRede** no âmbito do PPI Softex / MCTI.

- **Aluno:** Ednardo Pinheiro Peixoto — Engenheiro Civil (UNIFOR), mestrando em Engenharia Elétrica (PPGEE/UFC), fundador da H2VSENSE (detecção de vazamento de hidrogênio com IoT e TinyML)
- **Professores:** Alyson Bezerra, Matheus Araújo e Rafael Carmo
- **Ferramentas:** Google Colab, Python (OpenCV, NumPy, SciPy, scikit-image, Matplotlib, pandas)

Construí um **mini dataset próprio** (copo × garrafa) na Atividade 1 e reutilizei esse mesmo dataset ao longo do curso, de modo que cada atividade aprofunda a análise das mesmas imagens: dos fundamentos de imagem digital até descritores locais, textura e classificação.

## Mapa do repositório

| # | Atividade | Tema | Pasta / arquivo |
|---|---|---|---|
| 1 | Obrigatória — U1 C1 T2 | Fundamentos: resolução, cor, quantização e formato | [`Atividade1_Ednardo.ipynb`](./Atividade1_Ednardo.ipynb) |
| 2 | Obrigatória — U2 C1 T1 | Suavização, remoção de ruído e detecção de bordas | [`atividade2-suavizacao-bordas/`](./atividade2-suavizacao-bordas) |
| 3 | Obrigatória — U2 C1 T3 | Filtragem no domínio da frequência e análise de ruído | [`atividade3-filtragem-frequencia/`](./atividade3-filtragem-frequencia) |
| 4 | Obrigatória — U3 C1 | Pipeline: segmentação, morfologia e extração de características | [`atividade4-segmentacao-morfologia/`](./atividade4-segmentacao-morfologia) |
| 5 | Obrigatória — U3 C2 | Análise global, local e de textura no dataset próprio | [`atividade5-analise-global-local-textura/`](./atividade5-analise-global-local-textura) |
| 6–9 | Opcionais | Relatórios técnicos (PDF) | [`atividades-opcionais/`](./atividades-opcionais) |

```
dataset/
  classe_A_copo/        copo1.jpg ... copo5.jpg
  classe_B_garrafa/     garrafa1.jpg ... garrafa5.jpg
Atividade1_Ednardo.ipynb
atividade2-suavizacao-bordas/Atividade2_Ednardo.ipynb
atividade3-filtragem-frequencia/Atividade3_Ednardo.ipynb
atividade4-segmentacao-morfologia/Atividade4_Ednardo.ipynb
atividade5-analise-global-local-textura/Atividade5_Ednardo.ipynb
atividades-opcionais/
  Atividade6_Inspecao_Usinas_FV_por_Drone.pdf
  Atividade7_Dominio_da_Frequencia.pdf
  Atividade8_Segmentacao_Morfologia_Caracteristicas.pdf
  Atividade9_Kaggle_Severstal.pdf
README.md
```

## Sobre as imagens

Fotos autorais, capturadas com smartphone Motorola Edge 30 Neo, sem filtros ou embelezamento automático, variando iluminação (natural, artificial e sombra), ângulo e distância (entre 30 cm e 1 m). **Copo:** porcelana branca com estampa colorida e alça. **Garrafa:** garrafa térmica preta fosca, com tampa e argola. Os notebooks 4 e 5 trazem as imagens embutidas (base64), então rodam no Colab sem depender de upload.

---

## Atividade 1 — Fundamentos de Processamento Digital de Imagens

**Unidade 1 | Capítulo 1 | Tarefa 2** · Profs. Alyson Bezerra / Matheus Araújo

Explorei conceitos fundamentais de PDI no meu mini dataset:

- **Parte A — Resolução:** impacto visual e técnico de reduzir a resolução espacial (100%, 50%, 20%)
- **Parte B — Espaço de cor:** RGB, HSV e escala de cinza, com análise isolada dos canais R, G e B
- **Parte C — Quantização:** redução de níveis de cinza (256, 64, 32, 2 níveis)
- **Parte D — Formato de arquivo:** JPEG (com perdas) × PNG (sem perdas)
- **Parte E — Estrutura do dataset:** organização das imagens em pastas por classe

## Atividade 2 — Suavização, Remoção de Ruído e Detecção de Bordas

**Unidade 2 | Capítulo 1 | Tarefa 1** · Prof. Rafael Carmo

- **Parte 1 — Seleção das imagens:** 2 imagens por classe com maior indício de degradação, justificadas pela nitidez (variância do Laplaciano)
- **Parte 2 — Filtros de suavização:** Média (3×3, 5×5), Gaussiano (σ = 1, σ = 3) e Mediana (3×3, 5×5), com análise da variância dos níveis de cinza
- **Parte 3 — Bordas sem suavização:** Sobel, Prewitt (implementado manualmente) e Canny (dois limiares), avaliando bordas falsas e sensibilidade a ruído
- **Parte 4 — Bordas após suavização:** reaplicação dos detectores após o filtro mais adequado, com comparação quantitativa e conclusão crítica

## Atividade 3 — Filtragem de Imagens e Análise de Ruído (Domínio da Frequência)

**Unidade 2 | Capítulo 1 | Tarefa 3** · Prof. Rafael Carmo

- **Parte 1 — Seleção:** 1 imagem por classe, com resolução, formato e características
- **Parte 2 — Ruído:** Gaussiano (μ = 0, σ = 25) e Sal e Pimenta (2% dos pixels), com impacto visual e estatístico
- **Parte 3 — Passa-baixa gaussiano via FFT:** dois cortes, avaliando o compromisso entre remoção de ruído e perda de detalhe
- **Parte 4 — Passa-alta via FFT:** realce de bordas e estruturas de alta frequência
- **Parte 5 — Comparação final:** variância em cada etapa do pipeline e conclusão sobre qual ruído mais degrada e qual filtro é mais adequado a cada caso

## Atividade 4 — Pipeline: Segmentação, Operações Morfológicas e Extração de Características

**Unidade 3 | Capítulo 1** · Prof. Alyson Bezerra

Implementei e interpretei o pipeline *imagem → segmentação → morfologia → identificação de objetos → características → análise* na imagem `coins` (scikit-image) e, em um apêndice, nas minhas fotos de copo e garrafa.

- **Segmentação:** comparei Otsu global, limiar adaptativo e **correção de fundo (top-hat) + Otsu**. O Otsu global falhou com o gradiente de iluminação; o top-hat + Otsu foi o escolhido.
- **Morfologia:** medi o efeito de erosão, dilatação, abertura e fechamento em área, número de componentes e buracos. Um fechamento grande fundiu moedas (21 objetos); a sequência adotada (preencher buracos → abertura r = 3 → fechamento leve r = 2 → remover componentes < 300 px) chegou aos **24 objetos corretos**, confirmados por **watershed** na transformada de distância.
- **Características:** 14 por objeto, em quatro famílias (geometria, momentos de Hu, textura GLCM e LBP), analisadas por coeficiente de variação e K-means + ANOVA.
- **Apêndice (copo × garrafa):** segmentação com GrabCut, critérios objetivos de qualidade de captura e verificação de quais características separam as duas classes.

## Atividade 5 — Análise Global, Local e de Textura no Mini Dataset Próprio

**Unidade 3 | Capítulo 2** · Prof. Rafael Carmo

Analisei o dataset da Atividade 1 em três níveis e comparei as famílias de descritores com um classificador 1-NN com validação *leave-one-out* (medida ilustrativa, 10 imagens):

- **Global:** média, variância, desvio e entropia; histogramas de intensidade e HSV, na imagem inteira e só no objeto. Na imagem inteira o fundo domina (médias das classes praticamente iguais: 135,4 × 134,8).
- **Local:** cantos Shi-Tomasi, blobs (LoG), **ORB + BFMatcher (Hamming) + RANSAC** em 45 pares e teste de robustez (rotação, contraste, borramento). O ORB funciona muito bem no copo (estampa) e mal na garrafa lisa.
- **Textura:** **GLCM** (32 níveis, 4 ângulos) e **LBP** uniforme em patches do objeto; contraste GLCM do copo cerca de 37× o da garrafa.
- **Resultado:** histograma da imagem inteira 0,40; estatística global 0,60–0,70; HSV do objeto e GLCM 0,90 (erro só no copo em contraluz); ORB e LBP 1,00. Conclusão: descrever **o objeto, e não a cena**, importa mais que a escolha do descritor.

## Atividades opcionais (6 a 9)

| # | Relatório | Destaque |
|---|---|---|
| 6 | [Fundamentos de imagens digitais aplicados à inspeção de usinas fotovoltaicas por drone](./atividades-opcionais/Atividade6_Inspecao_Usinas_FV_por_Drone.pdf) · Prof. Rafael Carmo | Projeto do sistema a partir do defeito físico: GSD, pixels por célula (IEC TS 62446-3), térmica radiométrica 14 bits, formatos e ordem de sacrifício com orçamento limitado |
| 7 | [Análise de imagens no domínio da frequência](./atividades-opcionais/Atividade7_Dominio_da_Frequencia.pdf) · Prof. Alyson Bezerra | Experimentos com filtros ideal, Butterworth e gaussiano; anelamento; PSNR de 20,2 → 26,7 dB com o melhor corte |
| 8 | [Segmentação, morfologia e extração de características](./atividades-opcionais/Atividade8_Segmentacao_Morfologia_Caracteristicas.pdf) · Prof. Alyson Bezerra | Fluxo morfológico com ruído e inspeção simulada de peças: forma detecta lasca, textura detecta risco |
| 9 | [Experimentos de visão computacional no Kaggle — Severstal Steel Defect Detection](./atividades-opcionais/Atividade9_Kaggle_Severstal.pdf) · Prof. Rafael Carmo | Análise do pipeline campeão (classificação + segmentação U-Net/FPN, pseudo-rótulos) e da métrica Dice |

## O que levo da capacitação

O fio condutor das atividades foi perceber que **as decisões de aquisição e de pré-processamento definem o teto do sistema**: resolução, iluminação, fundo e compressão pesaram mais nos meus resultados do que a escolha do algoritmo. Meu interesse é aplicar isso em **inspeção industrial e energia** (termografia de usinas solares, inspeção de superfícies e sensoriamento com IoT/TinyML).

## Contato

- GitHub: [EDNARDOPPEIXOTO99](https://github.com/EDNARDOPPEIXOTO99)
- LinkedIn: [linkedin.com/in/engednardopeixoto](https://www.linkedin.com/in/engednardopeixoto)
