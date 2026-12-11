# Análise Comparativa: Sistemas Fotovoltaicos com Estrutura Fixa e Tracker Solar

Estudo técnico e econômico comparando dois sistemas de geração fotovoltaica conectados à rede (**On-Grid**) de mesma potência instalada, simulados no software **PVsyst** com base nas usinas **UFV Alto Rodrigues (RN)** (estrutura fixa orientada ao Norte) e **UFV Tomé (CE)** (rastreamento solar de um eixo / *single-axis tracker*).

---

## Resumo Executivo

O estudo avaliou o impacto da estrutura de montagem e da irradiação local no desempenho energético e na viabilidade econômico-financeira de usinas solares On-Grid no Nordeste brasileiro:

- **Maior geração e produtividade no tracker:** a **UFV Tomé** (*single-axis tracker*) atingiu **5.043,65 MWh/ano** e produtividade específica de **1.955 kWh/kWp·ano**, representando um **ganho energético relativo de +13,72%** frente à **UFV Alto Rodrigues** (estrutura fixa), que registrou **4.435,05 MWh/ano** e **1.714 kWh/kWp·ano**.
- **Desempenho relativo (PR) e perdas:** o sistema com *tracker* apresentou **PR de 78,21%** contra **82,08%** da estrutura fixa, refletindo maior complexidade/movimentação e irradiação média superior em Tomé (**6,85 kWh/m²/dia** vs. **5,72 kWh/m²/dia** em Alto Rodrigues). Ainda assim, o ganho de captação solar superou as perdas adicionais.
- **Viabilidade econômica:** no cenário avaliado (potência de referência de **2,6 MWp**, horizonte de **25 anos**, tarifa média de **R$ 0,60/kWh** e O&M anual de **1,2%** do investimento), o *tracker* exigiu CAPEX maior (**R$ 11,7 milhões** vs. **R$ 10,4 milhões**), porém alcançou **LCOE menor** (**R$ 0,1206/kWh** vs. **R$ 0,1219/kWh**) e **payback simples próximo de 4 anos** em ambos os casos (**4,05 anos** vs. **4,10 anos**).

---

## Principais Tabelas Comparativas

### 1. Indicadores Técnicos e Energéticos

| Parâmetro | UFV Alto Rodrigues (Fixa) | UFV Tomé (Tracker) |
| :--- | :---: | :---: |
| **Potência Instalada (kWp)** | 2.587 | 2.580 |
| **Energia Anual (MWh/ano)** | 4.435,05 | 5.043,65 |
| **Performance Ratio — PR (%)** | 82,08 | 78,21 |
| **Produtividade Específica (kWh/kWp·ano)** | 1.714 | 1.955 |
| **Irradiação Média (kWh/m²/dia)** | 5,72 | 6,85 |
| **Ganho Energético Relativo** | – | +13,72% |
| **Orientação** | Fixa – Norte (Az = 0°) | Tracker eixo Norte-Sul |
| **Localização** | Alto Rodrigues – RN | Limoeiro do Norte – CE |

### 2. Perdas de Desempenho (PVsyst)

| Tipo de Perda | UFV Alto Rodrigues | UFV Tomé |
| :--- | :---: | :---: |
| **Sombreamento** | 0,0% | 0,0% |
| **Sujeira (*soiling*)** | 3,0% | 3,0% |
| **Cabos CC (DC losses)** | 1,2% | 1,3% |
| **Inversor (AC losses)** | 0,7% | 0,8% |
| **Perdas térmicas médias** | 5,2% | 4,9% |
| **LID (*Light Induced Degradation*)** | 0,6% | 0,6% |
| **Degradação média dos módulos** | 0,4%/ano | 0,4%/ano |
| **Perda global estimada** | ≈ 17,0% | ≈ 18,0% |

### 3. Indicadores Econômicos (Cenário de Referência: 2,6 MWp)

| Indicador | UFV Alto Rodrigues (Fixa) | UFV Tomé (Tracker) |
| :--- | :---: | :---: |
| **Energia anual (kWh)** | 4.435.050 | 5.043.650 |
| **Receita anual estimada (R$)** | R$ 2.661.030 | R$ 3.026.190 |
| **Investimento estimado — CAPEX (R$)** | R$ 10.400.000 | R$ 11.700.000 |
| **O&M anual (R$)** | R$ 124.800 | R$ 140.400 |
| **Lucro operacional anual (R$)** | R$ 2.536.230 | R$ 2.885.790 |
| **Payback simples (anos)** | 4,10 | 4,05 |
| **LCOE (R$/kWh)** | R$ 0,1219 | R$ 0,1206 |

---

## Conclusões

- O uso de **rastreamento solar de um eixo (*tracker*)** proporciona ganho energético relevante (**+13,72%**) e **LCOE inferior** em regiões com elevada irradiação solar direta, como o Nordeste brasileiro, ampliando a geração total e a receita operacional ao longo da vida útil da usina.
- Apesar de o investimento inicial ser superior (R$ 4,5 mi/MWp contra R$ 4,0 mi/MWp na premissa adotada), o **payback simples** permanece em torno de **4 anos**, tornando o *tracker* tecnicamente e economicamente atrativo quando o objetivo é maximizar a geração por área e o retorno no ciclo de vida.
- As **estruturas fixas** continuam sendo uma alternativa competitiva em cenários com menor custo inicial, menor demanda de manutenção, restrição orçamentária, ventos mais intensos ou particularidades de terreno.

---

## Contexto Acadêmico

- **Trabalho de Conclusão de Curso (Engenharia Elétrica — Universidade São Francisco, Campus Campinas Swift)**
- **Autoria:** Mayara Stéffany Mazetti Pereira e Pedro Fernando Bongiorno Elias da Silva
- **Orientação:** Dra. Annete S. Faesarella
