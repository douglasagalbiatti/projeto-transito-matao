<!-- Gerado por scripts/gerar_artefatos.py. Para mudar o texto, edite templates/relatorio_final_matao.md.j2. -->
# Relatório Executivo: Análise e Diagnóstico de Sinistros de Trânsito em Matão/SP (2015–2026)

**Autor:** Análise de Ciência de Dados  
**Fonte de Dados:** Infosiga SP (Movimento Paulista de Segurança no Trânsito)  
**Abrangência:** Município de Matão / SP (Código IBGE: 3529302)  
**Recorte:** 18/03/2015 a 30/10/2026  

> **Atualização automática:** números e conclusões condicionais são recalculados a cada novo mês de dados. A interpretação continua exigindo revisão humana. As correções feitas sobre o estudo de setembro de 2026 estão em `output/relatorios/ERRATA.md`.

---

## 1. Contexto e Objetivos

Matão é um polo industrial e agrícola localizado no centro-norte do Estado de São Paulo. O município abriga indústrias como Marchesan, Baldan e Citrosuco e é cortado pela **SP-310 (Rodovia Washington Luís)** e pela **SP-326 (Rodovia Brigadeiro Faria Lima)**.

O estudo buscou descrever:
- A evolução temporal e a distribuição por dia e hora;
- Os tipos de sinistro e os modais envolvidos;
- A distribuição dos óbitos entre vias urbanas e rodovias;
- O que um modelo de regressão logística consegue extrair das variáveis disponíveis.

---

## 2. Metodologia e Processamento de Dados

### 2.1 Coleta
Os dados vêm do **Infosiga SP**. Os arquivos estaduais são lidos em lotes de 20.000 linhas e filtrados por `cod_ibge == 3529302`, resultando em **4.163 registros** nesta atualização. Os meses recentes são baixados novamente a cada ciclo para incorporar revisões da fonte.

### 2.2 Tratamento
- **Contagens vazias:** viram `0`. Isso pode subestimar envolvidos: 99 de 215 atropelamentos têm `qtd_pedestre = 0`.
- **Coordenadas:** 3.730 registros têm coordenadas, e 3.724 estão na região de Matão. Coordenadas exatas se repetem muito: 1.071 registros estão em 40 pontos, e parte deles pode indicar uma referência, e não o local do impacto.
- **Gravidade:** `Com óbito`, `Com feridos graves`, `Com feridos leves`, `Sem feridos (ilesos registrados)` e `Sem informação de vítimas`.

### 2.3 Ressalvas Metodológicas
- **2015 a 2018:** só há sinistros fatais. Calcular letalidade com esses anos a infla.
- **Notificações:** são 1.929 registros, quase sempre sem dados de vítimas e veículos. Sua participação anual varia de 21% a 84% desde 2019, e parte pode repetir sinistros já registrados: há ao menos 20 grupos com mesma data, hora e via. A definição oficial do tipo de registro deve ser conferida no dicionário do Infosiga.
- **Base comparável:** letalidade, gravidade por modal e modelo usam **sinistros de 2019 em diante, sem notificações**. Mesmo assim, os totais anuais não medem tendência, porque 2019 tem só 73 sinistros fora das notificações.
- **Exposição:** não há fluxo de veículos nem frota, então volume não equivale a risco.

---

## 3. Principais Descobertas

### 3.1 Desfecho dos Registros
| Desfecho | Registros | % |
| :--- | :---: | :---: |
| Sem informação de vítimas | 1.907 | 45,8% |
| Com feridos leves | 1.754 | 42,1% |
| Com feridos graves | 292 | 7,0% |
| Com óbito | 143 | 3,4% |
| Sem feridos (ilesos registrados) | 67 | 1,6% |

Os 143 registros com óbito somam **150 vítimas fatais**. Os 1.907 registros sem informação não permitem afirmar que ninguém se feriu.

### 3.2 Letalidade por Tipo de Sinistro (base comparável)
Letalidade = sinistros com óbito ÷ sinistros do tipo.

| Tipo de Sinistro | Sinistros | Com óbito | Óbitos (pessoas) | Feridos graves (pessoas) | Letalidade |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Atropelamento** | 94 | 14 | 14 | 24 | **14,89%** |
| **Choque** | 270 | 32 | 33 | 37 | **11,85%** |
| **Outros** | 376 | 17 | 18 | 47 | **4,52%** |
| **Colisão** | 1.374 | 38 | 40 | 185 | **2,77%** |
| **Não disponível** | 78 | 0 | 0 | 5 | **0,00%** |

No conjunto, a letalidade do choque é **4,29 vezes** a da colisão (IC95% 2,73 a 6,73). Por tipo de via:

| Via | Choque | Colisão |
| :--- | :---: | :---: |
| Vias urbanas | 10,95% (23/210) | 1,67% (21/1.260) |
| Estradas e rodovias | 13,56% (8/59) | 14,16% (16/113) |

A diferença aparece nas vias urbanas; nas rodovias, as taxas são próximas.
Atropelamento e choque não podem ser ordenados com segurança (teste exato de Fisher, p = 0,472).
A base não informa a velocidade nem qual objeto foi atingido.

### 3.3 Modais
Entre os 2.249 registros com veículo ou pedestre informado, automóveis aparecem em 67,1%, motocicletas em 62,0%, caminhões em 9,3%, pedestres em 5,2%, bicicletas em 4,0% e ônibus em 1,5%.

A proporção de sinistros graves ou fatais com e sem moto, entre os sinistros da base comparável com vítimas informadas, é:

| Via | Com moto | Sem moto |
| :--- | :---: | :---: |
| Vias urbanas | 17,0% | 12,5% |
| Estradas e rodovias | 29,8% | 30,8% |

A base não liga cada vítima ao seu veículo. Ela não permite concluir que o motociclista é a figura mais vulnerável nem que a moto é o principal fator de gravidade.

### 3.4 Padrões Temporais
- **Horas:** os maiores volumes ocorrem às 17h (352), 18h (307) e 19h (271), seguidos das 13h (262). Essas três primeiras horas concentram 22,3% dos registros e 21,7% dos sinistros fatais.
- **Dias úteis e fins de semana:** contando todos os dias do calendário desde 2019, inclusive os 29,2% sem registro, as médias são **1,42** e **1,50 registros/dia**. A diferença é de 0,08 (IC95% -0,03 a 0,19; teste de Welch, p = 0,148). O resultado não demonstra diferença nem prova igualdade.
- **Dias da semana:** Sexta (1,66) e Sábado (1,66) têm as maiores médias; os demais dias variam de 1,33 a 1,39. Esse contraste é descritivo e deve ser confirmado em novos períodos.
- **Madrugada:** 20,8% dos registros de fim de semana ocorrem entre 22h e 5h, contra 11,1% nos dias úteis.

As relações com saída de fábricas, retorno do almoço e álcool são hipóteses, pois não são medidas aqui.

### 3.5 Geografia
- **Vias urbanas:** têm **82 dos 150 óbitos (55%)**, com letalidade de 2,1% na base completa.
- **Estradas e rodovias:** têm **61 óbitos (41%)**, com letalidade de 14,7%. SP-310 e SP-326 somam 59 óbitos. Outros 7 óbitos estão sem tipo de via informado.
- **Vias com mais sinistros, sem notificações:** SP 310 (204), AVENIDA BALDAN (124), RUA SINHARINHA FROTA (109), RUA SAO LOURENCO (108).

Com notificações, RUA SINHARINHA FROTA lideraria (477), mas 77% dos registros são notificações. O endereço do hospital fica nessa rua, o que indica possível registro do local de atendimento, ainda sem confirmação. Por isso, ela não deve ser tratada como a via mais crítica. Este estudo não analisa trevos específicos.

### 3.6 Modelo de Regressão Logística
Uma regressão logística ajustada nos 2.161 sinistros da base comparável com desfecho informado estima se houve ferido grave ou óbito (17,4% dos casos).

- **ROC-AUC:** 0,687 (IC 95%: 0,629 a 0,744); 0,5 equivale ao acaso.
- **PR-AUC:** 0,346, contra 0,174 do acaso.
- **Com limiar no risco médio:** sensibilidade de 61,1% e precisão de 31,4%.
- **Acurácia (limiar de 50%):** 82,6%, contra 82,6% de sempre prever a classe mais comum, e 50,3% de acurácia balanceada.
- **Validação cruzada (15 rodadas):** ROC-AUC de 0,667 ± 0,021.
- **Validação por ano:** treinado só com anos anteriores, ROC-AUC de 0,599 em 2022, 0,678 em 2023, 0,725 em 2024, 0,669 em 2025, 0,667 em 2026 (2026 até 10/2026).

**O modelo não supera a referência com o limiar de 50%, portanto as variáveis disponíveis não sustentam previsão de gravidade de casos individuais.**

Razões de chance com intervalo de 95%, mantendo as demais variáveis iguais (referência: via urbana, colisão e tarde):

- **Aumentam a chance de desfecho grave ou fatal:** bicicleta envolvida: 2,94 (IC 95%: 1,69 a 5,12); caminhão ou ônibus envolvido: 2,60 (IC 95%: 1,72 a 3,92); rodovia: 2,53 (IC 95%: 1,80 a 3,57); motocicleta envolvida: 2,42 (IC 95%: 1,70 a 3,44); tipo: choque: 2,08 (IC 95%: 1,43 a 3,01); madrugada (0h–6h): 1,85 (IC 95%: 1,20 a 2,86); noite (18h–24h): 1,45 (IC 95%: 1,09 a 1,93).
- **Reduzem a chance:** tipo: não informado: 0,34 (IC 95%: 0,13 a 0,88).

As limitações vêm dos dados, não do modelo: a base não traz velocidade, alcoolemia, uso de capacete ou cinto nem idade dos envolvidos. As razões de chance são associações, não causas, e o modelo usa dados conhecidos só depois do sinistro.

---

## 4. Recomendações

As ações abaixo são hipóteses a validar com contagem de tráfego, inspeção em campo e dados de velocidade e alcoolemia.

### A. Engenharia de Tráfego
- **Choques urbanos:** inspecionar os locais de choque em vias urbanas e identificar os objetos atingidos antes de instalar defensas.
- **Rodovias:** avaliar com a concessionária ou o órgão responsável os pontos de óbito na SP-310 e na SP-326.
- **Motocicletas:** avaliar bolsões de parada nos cruzamentos de maior fluxo.

### B. Fiscalização e Monitoramento
- **Velocidade:** medir a velocidade nas vias com mais óbitos antes de definir locais e horários de radares.
- **Dias com mais registros:** testar operações noturnas em Sexta e Sábado, medindo o resultado.
- **Qualidade do dado:** conferir com o Infosiga as notificações e as coordenadas repetidas.

### C. Educação e Conscientização
- **Empresas e trabalhadores:** promover campanhas de direção defensiva e uso correto de equipamentos de proteção.

---

## 5. Limitações do Estudo
- **Subnotificação:** sinistros leves resolvidos sem acionar os órgãos públicos não constam na base.
- **Notificações:** faltam dados de vítimas e veículos, e pode haver duplicidade.
- **Vítima sem veículo:** a base não indica em qual veículo cada vítima estava.
- **Falta de exposição:** não há fluxo de veículos nem frota.
- **Falta de variáveis comportamentais:** não há velocidade, consumo de álcool ou manutenção veicular.
- **Localização:** coordenadas e nomes de vias têm repetições e grafias diferentes.
- **Dados recentes:** o último ano é parcial e está sujeito a revisões.

---

## 6. Anexos e Arquivos Gerados
- **Base Limpa Consolidada:** `data/matao_limpo.csv`
- **Resumo Anual Estatístico:** `output/relatorios/resumo_anual_matao.csv`
- **Mapa Interativo, Gráficos e Resumo em PDF:** branch `artefatos`, que guarda apenas a versão mais recente
