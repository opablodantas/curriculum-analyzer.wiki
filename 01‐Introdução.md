### Triagem Inteligente de Currículos com IA

---

## 1. Visão Geral do Projeto

O **Curriculum Analyzer** é uma aplicação web desenvolvida em Python com o objetivo de **auxiliar o setor de Recursos Humanos na triagem e análise de currículos**, utilizando técnicas de **Processamento de Linguagem Natural (PLN)** e **Modelos de Linguagem de Grande Escala (LLMs)**.

A solução permite a **comparação automatizada entre currículos com a descrição de vagas**, gerando uma avaliação estruturada que inclui **pontuação, pontos fortes e pontos fracos** de cada candidato, sempre com foco em **apoio à tomada de decisão**, e não em substituição da análise humana.

---

## 2. Contexto e Motivação do Projeto

O projeto ganhou forma a partir de um **gatilho real observado no ambiente corporativo**. Durante uma conversa informal, uma colaboradora de uma pequena empresa comentou sobre:

* O **tempo elevado** necessário para verificar se um currículo se encaixa no perfil de uma vaga;
* O **acúmulo significativo de currículos** aguardando triagem;

A partir desses comentários, surgiu a ideia de desenvolver uma ferramenta que **reduzisse o esforço operacional da seleção**, automatizando a etapa inicial de triagem e oferecendo **insights objetivos** para acelerar o processo seletivo.

Desde sua concepção, o Curriculum Analyzer foi idealizado como uma **ferramenta de apoio**, atuando como um **assistente inteligente**, e não como um sistema decisório final.

---

## 3. Problema Abordado

Os processos tradicionais de triagem de currículos apresentam diversas limitações, entre elas:

* Alto volume de currículos para análise manual;
* Consumo excessivo de tempo dos recrutadores;
* Dificuldade em comparar múltiplos candidatos;
* Atrasos no avanço do processo seletivo.

Esses fatores impactam diretamente a **eficiência do recrutamento**, especialmente em cenários de grande demanda ou equipes reduzidas.

---

## 4. Proposta de Solução

O Curriculum Analyzer propõe uma solução baseada em **Inteligência Artificial**, capaz de:

* Interpretar automaticamente a descrição de uma vaga;
* Extrair informações relevantes de currículos em formato PDF;
* Comparar o perfil de cada candidato com os requisitos da vaga;
* Gerar uma avaliação padronizada e comparativa.

A aplicação entrega uma **análise estruturada**, facilitando a identificação de candidatos mais aderentes ao perfil desejado.

---

## 5. Público-Alvo

O projeto é pensado em ser direcionado principalmente para:

* Profissionais de Recursos Humanos;
* Analistas de recrutamento e seleção;
* Pequenas e médias empresas;
* Times de tecnologia interessados em IA aplicada ao RH;
* Uso acadêmico e projetos de portfólio.

---

## 6. Funcionalidades Principais

### 6.1 Seleção de Vaga

* Upload e leitura de descrições de vagas em formato PDF;
* Extração automática do texto da vaga.

### 6.2 Upload de Currículos

* Upload de até 3 currículos simultaneamente;
* Suporte a arquivos PDF;
* Extração automática do conteúdo textual.

### 6.3 Análise Automatizada

* Comparação entre vaga e currículos;
* Avaliação individual de cada candidato;
* Geração de nota de 0 a 100;
* Identificação de pontos fortes e pontos fracos.

### 6.4 Apresentação dos Resultados

* Resposta gerada em linguagem natural;
* Preferência por formato tabular;
* Interface simples e intuitiva via Streamlit.

---

## 7. Arquitetura e Tecnologias Utilizadas

### 7.1 Linguagem e Framework

* **Python**: linguagem principal do projeto;
* **Streamlit**: framework para construção da interface web interativa.

### 7.2 Inteligência Artificial

* **Groq API**: orquestração de chamadas para modelos LLM;
* **LLaMA 3.1 (8B Instant)**: modelo de linguagem utilizado para análise semântica e comparativa.

### 7.3 Processamento de Documentos

* **PyMuPDF (fitz)**: extração de texto de arquivos PDF.

### 7.4 Outros Recursos

* Cache de dados com `@st.cache_data` para otimização de desempenho;
* Uso de **Streamlit Secrets** para gerenciamento seguro de chaves de API;
* Expressões regulares para limpeza de saída do modelo.

---

## 8. Fluxo de Funcionamento (Alto Nível)

1. O usuário seleciona uma vaga em PDF;
2. A aplicação extrai o texto da vaga;
3. O usuário faz upload dos currículos;
4. O texto dos currículos é extraído automaticamente;
5. Um prompt estruturado é enviado ao modelo LLM;
6. A IA realiza a análise comparativa;
7. O resultado é apresentado na interface.

---

## 9. Considerações Éticas e Limitações

* A ferramenta **não substitui o julgamento humano**;
* Os resultados devem ser utilizados como **apoio à decisão**;
* Modelos de IA podem apresentar vieses;
* A qualidade da análise depende da clareza da vaga e do currículo;
* Recomenda-se sempre uma avaliação final por um profissional de RH.

