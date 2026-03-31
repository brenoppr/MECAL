# MECAL: Mascaramento por Agrupamento e Rotulagem com LLMs

> **Status:** Artigo Aceito! Atualmente em fase de desenvolvimento da versão *camera-ready*.

Bem-vindo ao repositório do **MECAL** (Mascaramento por Clusterização de Embeddings e Rotulagem Automática). 
Este projeto é de autoria de **Breno Valente Manhães**, **Guilherme Araujo Thomaz** e **Miguel Elias Mitre Campista**, desenvolvido em conjunto com a **Rede Nacional de Ensino e Pesquisa (RNP)**.

> 🔗 **Repositório Oficial:** [https://github.com/GTA-UFRJ/MECAL](https://github.com/GTA-UFRJ/MECAL)

Este repositório faz parte do meu portfólio pessoal e contém o código-fonte desenvolvido para resolver um problema crítico na área de Segurança da Informação: o compartilhamento seguro de bases de dados de incidentes de redes.

---

## 📖 Sobre o Projeto

A disseminação de *logs* textuais de ferramentas de segurança (como OpenVAS e Nessus) é frequentemente limitada pela presença de informações sensíveis ou identificadores únicos de infraestruturas cibernéticas. O compartilhamento desses dados seria fundamental para a colaboração em pesquisas e o treinamento de novas defesas, mas esbarra fortemente em restrições de privacidade.

O algoritmo **MECAL** propõe uma solução robusta ao combinar:
1. **Modelos de Linguagem baseados em Transformers:** Para gerar *embeddings* que refletem a similaridade semântica das descrições de vulnerabilidades.
2. **K-Means:** Para agrupar incidentes e falhas semelhantes.
3. **LLMs (Large Language Models):** Utilizamos o modelo *Llama 3.1* (via Ollama) para extrair as características centrais de cada grupo e gerar rótulos genéricos, substituindo perfeitamente os textos contendo identificadores e IPs expostos.

Dessa forma, a base de dados é anonimizada preservando sua utilidade semântica para análises estatísticas e treinamento de modelos de Machine Learning.

## 🚀 Principais Resultados

Nossos experimentos avaliaram a segurança e a usabilidade dos *datasets* anonimizados. O MECAL demonstrou:
- **Redução de Risco:** Queda expressiva na unicidade das strings e menor entropia, bloqueando efetivamente ataques focados em reconstrução da informação sensível.
- **Utilidade Analítica Preservada:** Aumento no *F1-Score* e estabilidade da *Mutual Information* quando comparado aos *logs* mascarados de formas convencionais.
- **Custo-Benefício Computacional:** Derivamos uma fórmula analítica de O(n·k) capaz de prever o impacto de hardware de acordo com o tamanho da base de incidentes.

*(O artigo completo será disponibilizado em breve na sua versão final!)*

## 🛠️ Tecnologias e Implementação

As tecnologias e ferramentas centrais do projeto incluem:
- **Linguagem:** Python 3.10+
- **Modelagem de Linguagem:** [Ollama](https://ollama.com) executando o **llama3.1** (capacidade de inferência nativa em GPU ou CPU).
- **Processamento NLP & Clusters:** `Sentence-Transformers` (embeddings de sentenças baseadas em PyTorch), `scikit-learn` (K-Means), Numpy, Scipy.
- **Infraestrutura:** Docker e Docker Compose para garantir que as validações e testes sejam 100% reprodutíveis.

## ⚙️ Reprodução

O repositório foi construído visando reprodutibilidade. Como as bases originais do OpenVAS têm divulgação restrita, incluímos um dataset sintético que mantém as propriedades estatísticas (em até 5% de variação) para a demonstração do protocolo de privacidade e experimentos de custo.

A configuração de ambiente mais simples é através do Docker:

1. Instale e configure o Ollama:
```bash
ollama serve
ollama pull llama3.1
```
2. Após clonar este repositório, rode os utilitários via Compose:
```bash
docker compose up --build
```
Isso validará automaticamente o pré-processamento, a geração de rótulos por meio da comunicação com a API do Ollama e a criação do novo dataset exportado em `dataset/after_MECAL.csv`.

---
*Para informações completas de execução, scripts analíticos e validações locais ou focadas em GPU, por favor verifique o [Repositório Oficial do GTA-UFRJ](https://github.com/GTA-UFRJ/MECAL).*
