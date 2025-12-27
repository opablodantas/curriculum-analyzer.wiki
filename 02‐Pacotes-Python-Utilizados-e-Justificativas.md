
O **Curriculum Analyzer** foi desenvolvido com um conjunto enxuto e bem definido de bibliotecas Python, escolhidas para atender requisitos específicos de **interface**, **processamento de documentos**, **integração com IA** e **desempenho**.

A seguir, irei detalhas os pacotes utilizados, bem como suas contribuições para o funcionamento da aplicação.


### Streamlit

**Pacote:** `streamlit`

**Função no projeto:**
O Streamlit é o **framework principal da aplicação**, sendo responsável pela criação da interface web interativa.

**Motivos da escolha:**

* Facilidade e rapidez na construção de aplicações web em Python;
* Curva de aprendizado baixa;
* Excelente integração com projetos de Data Science e IA;
* Atualização automática da interface a cada interação do usuário.

**Como agrega valor à aplicação:**

* Permite upload de arquivos PDF de forma simples;
* Organiza a interface em colunas, sidebar e seções;
* Fornece feedback visual ao usuário (spinners, mensagens informativas);
* Facilita a apresentação dos resultados gerados pela IA.

No projeto, o Streamlit é utilizado para:

* Configuração da página;
* Upload de currículos;
* Seleção da vaga;
* Exibição do resultado da análise;
* Gerenciamento de estado e cache de dados.

---

### Groq

**Pacote:** `groq`

**Função no projeto:**
Responsável pela **integração com modelos de linguagem de grande escala (LLMs)**, permitindo o envio de prompts e o recebimento das análises geradas pela IA.

**Motivos da escolha:**

* Alta performance na inferência de modelos LLM;
* Facilidade de uso da API;
* Compatibilidade com modelos como **LLaMA 3.1**;
* Boa relação custo-benefício para aplicações de análise textual.

**Como agrega valor à aplicação:**

* Permite a análise semântica profunda dos currículos;
* Realiza comparações complexas entre vaga e candidatos;
* Gera respostas estruturadas, interpretáveis e em linguagem natural;
* Automatiza uma tarefa que seria altamente custosa manualmente.

A Groq API é o **núcleo de "inteligência"** do sistema, sendo responsável pela triagem automatizada.

---

### PyMuPDF (fitz)

**Pacote:** `PyMuPDF` (`fitz`)

**Função no projeto:**
Realiza a **extração de texto de arquivos PDF**, tanto das vagas quanto dos currículos.

**Motivos da escolha:**

* Alta performance na leitura de PDFs;
* Boa precisão na extração textual;
* Suporte a múltiplas páginas;
* Biblioteca madura e bem documentada.

**Como agrega valor à aplicação:**

* Permite trabalhar diretamente com arquivos PDF reais;
* Elimina a necessidade de conversão manual de documentos;
* Garante que o conteúdo analisado pela IA seja fiel ao documento original.

Sem o PyMuPDF, a aplicação não conseguiria interpretar os currículos nem a descrição das vagas.

---

### OS

**Pacote:** `os` (biblioteca padrão)

**Função no projeto:**
Manipulação de caminhos de arquivos e leitura do diretório onde as vagas estão armazenadas.

**Motivos da escolha:**

* Biblioteca padrão do Python;
* Portabilidade entre sistemas operacionais;
* Confiabilidade e simplicidade.

**Como agrega valor à aplicação:**

* Permite listar automaticamente as vagas disponíveis;
* Facilita a organização dos arquivos PDF;
* Torna o projeto mais flexível e escalável.

---

### RE (Expressões Regulares)

**Pacote:** `re` (biblioteca padrão)

**Função no projeto:**
Realiza a **limpeza da resposta gerada pelo modelo de linguagem**, removendo possíveis marcas indesejadas.

**Motivos da escolha:**

* Alto poder de processamento de texto;
* Biblioteca padrão do Python;
* Ideal para sanitização de strings.

**Como agrega valor à aplicação:**

* Remove resíduos de tags ou marcações geradas pelo modelo;
* Melhora a legibilidade do resultado apresentado ao usuário;
* Garante uma saída mais limpa e profissional.

---

### Cache do Streamlit

**Recurso:** `@st.cache_data`

**Função no projeto:**
Armazena temporariamente os dados extraídos dos PDFs para evitar reprocessamento desnecessário.

**Motivos da escolha:**

* Redução de custo computacional;
* Melhoria significativa de desempenho;
* Experiência de usuário mais fluida.

**Como agrega valor à aplicação:**

* Evita reprocessar PDFs idênticos;
* Reduz o tempo de resposta da aplicação;
* Otimiza o uso de recursos, especialmente em aplicações com IA.

---

## Considerações sobre a Escolha dos Pacotes

A escolha dos pacotes priorizou:

* **Simplicidade**;
* **Performance**;
* **Manutenção**;
* **Foco em IA aplicada ao negócio**.

O resultado é uma aplicação:

* Leve;
* Modular;
* Fácil de evoluir;


