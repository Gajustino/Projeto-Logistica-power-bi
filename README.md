# Dashboard de Logística — Power BI  

Este projeto foi desenvolvido para analisar, visualizar e apresentar de forma clara e interativa os principais indicadores logísticos da operação, ajudando a identificar gargalos, medir performance e apoiar decisões estratégicas.  

📊 **[Clique aqui para visualizar o Dashboard no Power BI](https://app.powerbi.com/view?r=eyJrIjoiZTM3YzRlYjgtODkyYi00NTQxLWIwNGUtYTNlOWEwNDgzZjY1IiwidCI6Ijc5YzcwOGI2LWRkODMtNDgwYS04ZDNkLTI5YTYyZTg3N2IyMSJ9)**  

**[Clique aqui para visualizar o template do Dashboard, feito no Figma](https://www.figma.com/community/file/1552726385687065939)**


---

## 🎯 Objetivo  
Criar um dashboard interativo para monitorar indicadores logísticos e apoiar a tomada de decisão, com foco em:  
- Cumprimento de prazos de entrega (On Time / In Full).  
- Monitoramento de atrasos e desvios por estado, transportadora e segmento de cliente.  
- Cálculo do índice volumétrico e análise de eficiência no uso de peso x espaço.  
- Custos logísticos por região e transportadora.  
- Receita, custo e spread (lucro líquido por kg).  

---

## 🛠️ Ferramentas Utilizadas  
- **Power BI Desktop**  
  - Segmentações dinâmicas, botões de navegação e tooltips personalizados.  
  - Medidas DAX para cálculo de KPIs (OTIF, Spread, Índice Volumétrico, Custo/Receita por Kg).  
  - Gráficos de barras, colunas, cartões, gauge e sankey para visualização interativa.  

---

## 🚀 Funcionalidades e Destaques  

### Página 1 – Visão Geral  
- KPIs principais: quantidade de notas fiscais, faturamento, volume movimentado, % atrasos e % desvios.  
- Indicadores de **OTIF (On Time In Full)** com meta.  
- Faturamento e lucro por transportadora.  
- Lucro por segmento de cliente.  
- Lucro mensal detalhado.  
![Página 1](img/pagina1.png)  

---

### Página 2 – Informações Operacionais  
- Comparação de entregas concluídas vs. entregas com desvio.  
- Entregas no prazo vs. entregas em atraso.  
- Tabela operacional por UF: entregas, atrasos, in full e desvios.  
- Índice volumétrico (gauge) com meta 1,00.  
- Volumes movimentados por segmento de cliente.  
![Página 2](img/pagina2.png)  

---

### Página 3 – Financeiro  
- Faturamento total, lucro, custo e receita por kg.  
- Spread por kg detalhado por transportadora e segmento de cliente.  
- Análise sankey: transportadora → região → segmento de cliente.  
- Faturamento mensal por ano.  
![Página 3](img/pagina3.png)  

---

## 🗂️ Organização do Modelo de Dados  
- **Tabela Fato:** `Notas_Fiscais` (dados de transporte e entregas).  
- **Tabelas de Dimensão:** Clientes, Transportadoras, Volumes.  
- **Medidas DAX:** criadas para cálculo de OTIF, atrasos, spreads, índices volumétricos e métricas financeiras.  

---

## 💡 Principais Insights  
- **OTIF médio abaixo da meta em algumas transportadoras**, mostrando oportunidades de renegociação ou ajustes.  
- **Índice volumétrico > 1,00** em parte das operações, indicando uso excessivo de volume em relação ao peso.  
- **Spread negativo em alguns cenários** revela prejuízo por kg transportado.  
- Segmentos como **Varejo e Agro** apresentaram maior contribuição no lucro, enquanto **Combustíveis e Bebidas** mostraram margens mais estreitas.  

---

## 📌 Como usar este repositório  
1. Acesse o dashboard publicado pelo link acima.  
2. Explore os KPIs e análises por transportadora, região e segmento.  
3. Utilize os botões de navegação e tooltips para insights adicionais. 