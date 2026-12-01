# TartanAviation — Operações Aéreas no Espaço Terminal

Publicado no Kaggle: https://www.kaggle.com/code/gonaldomichael/tartanaviation-opera-es-a-reas-no-espa-o-terminal

Pipeline de análise de operações aéreas no espaço terminal com o dataset TartanAviation (Carnegie Mellon University, repo castacks/TartanAviation). Três modalidades sincronizadas: visão (cerca de 3,1 milhões de imagens em 550 vídeos de KAGC com bounding boxes de aeronaves, distância e tipo), rádio ATC (cerca de 3.374 horas em 677 arquivos diários, KAGC e KBTP) e trajectórias ADS-B (661 dias com posição, altitude, velocidade e rumo). Recolha em dois aeroportos perto de Pittsburgh: KAGC (Allegheny County Airport, com torre) e KBTP (Pittsburgh-Butler Regional Airport, sem torre), entre 2020 e 2023. Licença de dados CC BY 4.0.

## História do projecto

Uma curiosidade que não me largava: queria criar um modelo preditivo para responder a perguntas que sempre tive. Como é que os voos entram, aterram e descolam no espaço terminal? O que é que os pilotos e os controladores de tráfego aéreo dizem nas comunicações rádio? A meteorologia influencia as operações? Procurei um dataset público, o TartanAviation da Carnegie Mellon University, no GitHub. Foi recolhido entre 2020 e 2023 em dois aeroportos perto de Pittsburgh, o Allegheny County Airport, que tem torre, e o Pittsburgh-Butler Regional Airport, sem torre. Tem três modalidades sincronizadas: cerca de 3,1 milhões de imagens em 550 vídeos com bounding boxes de aeronaves, 677 arquivos diários de rádio ATC e 661 dias de trajectórias ADS-B com posição, altitude, velocidade e rumo.

## Objectivo do estudo

Construir um pipeline de dados completo sobre operações aéreas no espaço terminal: descarregar amostras das três modalidades, perceber as variáveis de cada uma, responder a sete perguntas de investigação com números verificados, ligar as modalidades entre si e treinar um classificador de fases de voo como modelo preditivo.

## Estrutura do repositório

* TartanAviation_Analise_Espaco_Terminal.ipynb: análise completa, célula a célula (Databricks)
* data: todos os resultados em CSV, com todas as linhas e variáveis (trajectórias classificadas, registos de aproximação e descolagem, perfis, detecções de visão, clips de rádio, estrutura do áudio, estatísticas oficiais do dataset, meteorologia, transcrição ASR, resultados de ML)
* frames: 10 imagens dos voos com as caixas de detecção do dataset (Pilatus PC-12/47E em aproximação a KAGC)
* frames_solo: 7 imagens dos frames finais do vídeo 1_2022-09-09-13-14-17, do instante em que o snapshot ADS-B regista 3 aeronaves estacionadas no solo de KAGC (a 79, 266 e 602 m da câmara, sem caixa: o dataset não rotula aeronaves no solo)
* requirements.txt: dependências

## As sete perguntas de investigação

1. Que fases de voo existem no espaço terminal? Classificação de 1.043 trajectórias em cinco fases com regras documentadas e limiares verificados.
2. Como evoluem altitude e velocidade na aproximação? Perfil médio de 297 aproximações, da entrada no terminal à pista.
3. Como evoluem na descolagem? Perfil médio de 100 descolagens e comparação directa com as aproximações à mesma distância.
4. Que tipos de aeronave operam? Aviação geral dominante, com as estatísticas oficiais do dataset e os tipos da amostra de visão.
5. Como se distribui o tráfego ao longo do dia? Agregação por hora dos 550 vídeos e cruzamento com o total de aeronaves.
6. Que padrões tem o rádio ATC? Ocupação, picos e silêncios do dia de rádio KBTP a partir dos metadados dos clips.
7. A meteorologia influencia as operações? Aeronaves por vídeo segundo visibilidade, cobertura de céu e fenómenos.

## Modelo preditivo

Classificador de fase de voo treinado com as features cinemáticas das trajectórias: LogisticRegression (acurácia 0,823) e RandomForest (acurácia 1,000) com split estratificado 80/20. As features mais importantes são a variação de altitude e a variação de distância à pista, o que reproduz as regras da classificação inicial e valida o pipeline de ponta a ponta.

## Transcrição do rádio (ASR)

Os ficheiros .txt do rádio são metadados (início, fim, duração), não transcrições. As conversas foram transcritas localmente com faster-whisper a partir dos ficheiros .wav; o áudio ATC de banda estreita é difícil e o texto é best-effort. Foi extraída uma comunicação real de circuito de tráfego (downwind 36) num aeroporto sem torre, onde os pilotos se anunciam entre si.

## Como reproduzir

1. Importar o notebook no Databricks (ou noutro ambiente Jupyter) e executar a célula de instalação (%pip) ou instalar as dependências com pip install -r requirements.txt.
2. Descarregar as amostras do dataset com os scripts oficiais do repo castacks/TartanAviation (ta_download e ta_run, apenas Python standard library, retomáveis, com opção de dry run). O notebook descarrega para /tmp/tartan_aviation: amostra de visão KAGC, dia de rádio KBTP e cenas ADS-B processed. O dataset completo (na ordem dos terabytes) obtém-se com os mesmos scripts; os CSV deste repositório contêm todas as linhas e variáveis das tabelas produzidas pela análise.
3. Executar as células por ordem; cada célula documenta objectivo, inputs, outputs e nota.

## Kaggle

O estudo está publicado no Kaggle: https://www.kaggle.com/code/gonaldomichael/tartanaviation-opera-es-a-reas-no-espa-o-terminal

Para reproduzir a partir deste repositório, o notebook também pode ser executado directamente no Kaggle:

1. Importar o notebook a partir deste repositório: no Kaggle, Code → New Notebook → File → Import Notebook → colar o URL do ficheiro TartanAviation_Analise_Espaco_Terminal.ipynb deste repositório.
2. Anexar os dados: Add Input → Upload → dataset criado a partir das pastas data (28 CSVs), frames (10 imagens) e frames_solo (7 imagens) deste repositório; os ficheiros ficam disponíveis em /kaggle/input/. A célula I2 detecta o ambiente: sem o vídeo 2 (10,8 GB, não descarregado pelas células STEP) usa automaticamente as imagens pré-extraídas de frames_solo e a tabela data/df_solo.csv.
3. Ligar a Internet nas definições do notebook (necessário para o pip install e para os downloads com os scripts oficiais do dataset).
4. Executar todas as células (Save & Run All) e publicar, com o título TartanAviation — Operações Aéreas no Espaço Terminal (visão, rádio ATC, ADS-B).

## Dataset e citação

Dataset: castacks/TartanAviation, Carnegie Mellon University, licença CC BY 4.0. Recolha 2020 a 2023 em KAGC (com torre) e KBTP (sem torre), Pittsburgh.

## Nota

* A análise local usa amostras do dataset (1 vídeo de visão, 1 dia de rádio, 500 de 36.305 cenas ADS-B); os CSV incluem todas as linhas dessas amostras.
* Os bins junto à pista têm valores congelados de interpolação (holds) do ADS-B processed.
* Os tipos de aeronave existem apenas nos labels de visão.
* O RandomForest reaprende as regras da classificação da P1; é um prova-de-conceito do pipeline, não uma descoberta nova.