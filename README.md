# Análise de Receita por Plano, Internet e Região  
## Comparação entre Ultimate e Surf, impacto da Internet e avaliação regional

## Objetivo do Projeto
O objetivo deste projeto é analisar o comportamento de receita dos clientes de telecomunicações, comparando os planos **Ultimate** e **Surf**, avaliando o impacto da Internet na receita adicional e verificando possíveis diferenças entre regiões (com foco em NY–NJ).  
A análise inclui:

- tratamento e padronização dos dados  
- criação de colunas auxiliares  
- agregação mensal  
- comparação entre planos  
- avaliação do impacto da Internet  
- análise regional  
- conclusões estratégicas  

---

## Preparação e Transformação dos Dados

### **1. Arredondamento e padronização**
- Valores de receita foram arredondados para facilitar a interpretação.  
- Colunas auxiliares foram criadas para identificar excedentes e receita adicional.

### **2. Agregação mensal**
- A receita foi consolidada por mês, permitindo observar tendências e estabilidade ao longo do tempo.

### **3. Importância das transformações**
Essas etapas foram essenciais para:

- reduzir ruído nos dados  
- permitir comparações consistentes  
- identificar padrões reais de comportamento  

---

## Principais Resultados

### **1. Ultimate garante receita média maior e mais estável**
- O plano **Ultimate** apresenta:
  - maior receita média por cliente  
  - menor variação mensal  
  - comportamento mais previsível  

Isso o torna o plano mais seguro em termos de lucratividade.

---

### **2. Surf tem receita menor, mas pode gerar ganhos extras**
- O plano **Surf** possui:
  - receita média mais baixa  
  - maior dependência de excedentes  
  - potencial de receita adicional quando há uso acima do limite  

Apesar de menos lucrativo, pode ser otimizado.

---

### **3. Internet é o principal fator de receita adicional**
- Clientes com Internet geram **significativamente mais receita**.  
- A Internet é o maior driver de aumento de faturamento no dataset.

---

### **4. NY–NJ não diferem das demais regiões**
- A análise mostrou que:
  - não há diferença significativa na receita média entre NY–NJ e outras regiões  
  - o comportamento de consumo é semelhante  

---

## Conclusão Geral

A análise mostra que:

- **Ultimate** é o plano mais lucrativo e estável.  
- **Surf** pode continuar sendo oferecido, mas precisa de ajustes para equilibrar limites e lucratividade.  
- A **Internet** é o maior impulsionador de receita adicional.  
- **NY–NJ** não apresenta comportamento distinto em relação às demais regiões.  
- As decisões de arredondamento, criação de colunas auxiliares e agregação mensal foram fundamentais para chegar a conclusões confiáveis.

---

## Recomendações

- **Manter ambos os planos**, mas revisar o Surf para melhorar margens.  
- **Incentivar adesão à Internet**, dado seu impacto direto na receita.  
- **Monitorar mensalmente** a estabilidade da receita por plano.  
- **Avaliar novos limites ou pacotes** para o Surf, reduzindo dependência de excedentes.  

---

## Tecnologias Utilizadas
- Python  
- Pandas / NumPy  
- Visualização (Matplotlib / Seaborn)  
- Jupyter Notebook  

---

## Estrutura do Repositório
