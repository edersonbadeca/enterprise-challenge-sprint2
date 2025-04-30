# FIAP - Faculdade de Informática e Administração Paulista

<p align="center">
<a href= "https://www.fiap.com.br/"><img src="assets/logo.png" alt="FIAP - Faculdade de Informática e Admnistração Paulista" border="0" width=40% height=40%></a>
</p>

<br>

<p align="center">
<img src="assets/dot_a.png" alt=".a made by people for people" border="0" width=50% height=50% align="center">
</p>
<br>

# Enterprise challenge - Sprint 2

## 👨‍🎓 Integrantes:
- <a href="https://www.linkedin.com/in/ederson-badeca/">Ederson Luiz Badeca dos Santos</a>


## 👩‍🏫 Professores:
### Tutor(a)
- <a href="https://www.linkedin.com/company/inova-fusca">Leonardo Ruiz Orabona</a>
### Coordenador(a)
- <a href="https://www.linkedin.com/in/profandregodoi/">André Godoi Chiovato</a>

## Link video do youtube

- [Link do vídeo](https://youtu.be/d_WgQ_ZU-sU)

## 📜 Descrição

Este projeto utiliza dados de NDVI (Normalized Difference Vegetation Index) para análise e previsão de produtividade agrícola. A solução desenvolvida realiza o processamento, limpeza e extração de features a partir de dados históricos de NDVI, permitindo a criação de um produto de dados estruturado para consumo em modelos de aprendizado de máquina.

### Principais etapas do projeto:

1. **Carregamento e limpeza de dados**: Os dados de NDVI são carregados de uma planilha Excel, tratados para remoção de inconsistências e enriquecidos com informações adicionais, como mês e ano.
2. **Extração de features**: São calculadas métricas como NDVI médio anual, NDVI médio nos períodos de floração e colheita, além dos valores máximos e mínimos anuais.
3. **Armazenamento de dados**: As features extraídas são salvas em um diretório estruturado de feature store, permitindo fácil reutilização.
4. **Treinamento de modelos**: Dois modelos de regressão, Random Forest e KNN, são treinados para prever o NDVI médio anual com base nas features extraídas.
5. **Avaliação de modelos**: Os modelos são avaliados utilizando métricas como MAE, RMSE e R², além de visualizações comparativas entre valores reais e previstos.

A solução é implementada em Python, utilizando bibliotecas como `pandas`, `matplotlib`, `seaborn` e `scikit-learn`. O objetivo é fornecer insights sobre a produtividade agrícola e identificar padrões que auxiliem na tomada de decisões estratégicas.

## Detalhamento técnico

[Clique aqui para visualizar o detalhamento técnico](./document/ai_project_document_fiap.md)

## 📁 Estrutura de pastas

Dentre os arquivos e pastas presentes na raiz do projeto, definem-se:

- <b>.github</b>: Nesta pasta ficarão os arquivos de configuração específicos do GitHub que ajudam a gerenciar e automatizar processos no repositório.

- <b>assets</b>: aqui estão os arquivos relacionados a elementos não-estruturados deste repositório, como imagens.

- <b>config</b>: Posicione aqui arquivos de configuração que são usados para definir parâmetros e ajustes do projeto.

- <b>document</b>: aqui estão todos os documentos do projeto que as atividades poderão pedir. Na subpasta "other", adicione documentos complementares e menos importantes.

- <b>scripts</b>: Posicione aqui scripts auxiliares para tarefas específicas do seu projeto. Exemplo: deploy, migrações de banco de dados, backups.

- <b>src</b>: Todo o código fonte criado para o desenvolvimento do projeto ao longo das 7 fases.

- <b>README.md</b>: arquivo que serve como guia e explicação geral sobre o projeto (o mesmo que você está lendo agora).

## 🔧 Como executar o código

### Pré-requisitos
Certifique-se de que você possui os seguintes itens instalados em sua máquina:
- **Python 3.8+**
- **Bibliotecas Python**: `pandas`, `matplotlib`, `seaborn`, `scikit-learn`, `numpy`
- **Google Colab** importe o notebook para o colab, atualize os caminhos dos arquivos.


## 📋 Licença

<img style="height:22px!important;margin-left:3px;vertical-align:text-bottom;" src="https://mirrors.creativecommons.org/presskit/icons/cc.svg?ref=chooser-v1"><img style="height:22px!important;margin-left:3px;vertical-align:text-bottom;" src="https://mirrors.creativecommons.org/presskit/icons/by.svg?ref=chooser-v1"><p xmlns:cc="http://creativecommons.org/ns#" xmlns:dct="http://purl.org/dc/terms/"><a property="dct:title" rel="cc:attributionURL" href="https://github.com/agodoi/template">MODELO GIT FIAP</a> por <a rel="cc:attributionURL dct:creator" property="cc:attributionName" href="https://fiap.com.br">Fiap</a> está licenciado sobre <a href="http://creativecommons.org/licenses/by/4.0/?ref=chooser-v1" target="_blank" rel="license noopener noreferrer" style="display:inline-block;">Attribution 4.0 International</a>.</p>


