# Anotações do Curso da Data Science Academy: Fundamentos de Data Science e Inteligência Artificial

## Processo Data Driven

O processo *Data Driven*, como o próprio nome diz, é um processo orientado a dados, mas aqui vai um brave resumo do processo data driven:

`DADOS -> O que Aconteceu?, Porque Aconteceu?, Acontecerá Novamente?, O que deve ser feito? = Decisão -> Ação`

O valor desse processo, não está apenas nos dados ou na análise, mas sim no processo inteiro, onde começamos com os dados, fazemos essas perguntas aliadas ao descobrimento de respostas para cada uma delas e por fim tomamos uma decisão, levando a uma ação baseada nas repostas de cada pergunta feita dentro do processo.


## Fundamentos de DataScience - pt.2

## Tudo começa com a definição do problema:

    - Entendimento do objetivo do negócio;
    - Definição dos obejtuivos do projeto - ex: modelo preditivo se o cliente vai ou não cancelar um plano de assinatura;
    - Análise dos dados disponíveis;
    - Definição das métricas de sucesso;
    - Planejamento do projeto.

## Coleta e Armazenamento de Dados:

- Coleta e armazenamento de dados são nnormalmente responsabilidade de um engenheiro de dados.

## Preparação e limpeza de dados

Em **nenhuma empresa** você irá receber os dados limpos, desconfie sempre que te derem os dados "limpos".

Transformar dados brutos em um formato adequado para análise e modelagem, envolve etapas como:
    - Limpeza;
    - Transformação;
    - Ubtegração/combinação;
    - Codificação;
    - Redução.

## *Dados* x *Informação* x *Conhecimento*:

- *Dado* é um elemento bruto, que não tem significado em si mesmo. É uma representação simbólica (números, palavras, imagens e etc...) de um evento ou sem interpretação ou conteúdo, Ex: 
    - "23", "azul", "2023-06-12".

- *Informação* é o dado processado e organizado de maneira que tenha significado. Ela proporciona contexto, relevância e propósito, transformando dados em algo compreensível e útil, ex:
    - "23 Anos", "cor favorita azul, "Data de uma revolução...".

- *Conhecimento* é a aplicação e interpretação da informação combinada com a experiência e sabedoria. É a compreensão profunda que permite a tomada de decisões e ações baseadas na informação, ex:
    - saber que "**23 anos** é a idade média dos alunos de um curso específico" ou "a cor **azul** é preferida por uma maioria dis ckuebtes, o que pode influenciar no design dos produtos".

Em resumo ***dado*** é matéria prima, ***informação*** é dado estruturado e ***conhecimento*** é a interpretação e aplicação da informação para gerar valor e tomada de decisões

## Diferenças entre *modelagem PREDITIVA* e *modelagem ESTATÍSTICA* - **Exemplos de uso**: 

- Modelagem *Estatística*
    - **Usada para testar hipóteses** (por exemplo: efeito de um medicamento em uma doença);
    - Análises de pesquisa de mercado para entender a relação entre variáveis demográficas e comportamento de compra;

- Modelagem *Preditiva*
    - **Usada em negócios** para prever vendas futuras, compras de clientes ou detecção de fraudes;
    - Aplicações em engenharia para prever falhas de máquinas ou manutenção preditiva;

## Diferenças entre *modelagem PREDITA* e *modelagem ESTATÍSTICA* - **Ferramentas**:

Principais diferenças - Ferramentas técnicas

- Modelagem estatística:
    - Ferramentas: Linguagem R, STATA, SAS, SPSS, Python(*StatsModels*)
    - Técnicas: Regressão Linear, Regressão Logística, ANOVA, Análise de sobrevivência, Análise Fatorial, Métodos probabilísticos, etc;

- Modelagem Preditiva:
    - Ferramentas: Python(*Scikit-Learn, PyTorch, TensorFlow*), Linguagem R (*caret, randomForest*), Julia, Rust, C++, Java, JavaScript;
    - Técnicas: Árvores de decisão, Floresta Aleatória, Redes Neurais, Deep Learning, SVM, Boosting, Bagging, Regressão Linear, Regressão Logística, etc.

*ETL: Extração, Transformação e Carga*

## Avaliação e Teste:

Precisamos Avaliar e testar as soluções que criamos durante o projeto de Ciência de Dados.

    - Métodos de Avaliação (Definir métricas: se modelo == 95% de acurácia = fim do projeto);
    - Validação Cruzada;
    - Overfitting e Underfitting (Quando o modelo aprende os detalhes dos dados/Quando o modelo não aprende nada);
    - Curvas de Aprendizado (Gráficos);
    - Análise de Erros (Resíduos - Todo modelo possuí taxa de erros, nenhum modelo chega a 100% de acurácia, desconfie sempre se = 100%);
    - BenchMarking. 

## Entrega do Resultado:

A entrega varia conforme objetivo, público alvo e contexto do negócio - a definição do entregável, ocorre na fase de planejamento do projeto.

- Opções de entrega de resultados:

    1. Relatório técnico científico;
    2. Relatório Executivo;
    3. Dashboard Interativo ou Infográfico (com StoryTelling);
    4. Jupyter Notebook;
    5. Código Fonte + Documentação;
    6. API (Aplication Programming Interface);
    7. Aplicação Web para deploy do modelo de ML;
    8. Previsões de Modelo de ML em arquivo CSV;
    9. Previsões do modelo de ML em um Banco de Dados;
    10. Simplesmente Entregamos o arquivo do modelo de ML;

## Links

- [10 Livros para Desenvolver Habilidades complementares como cientista de dados](https://www.datascienceacademy.com.br/path-player?courseid=fundamentos-de-data-science-e-inteligencia-artificial&unit=665fca0cd156f29c780479d9Unit);
- [Business Analyticse Machine Learning Para Projetos de Data Science](https://www.datascienceacademy.com.br/course/business-analytics-e-machine-learning-para-projetos-de-data-science);


## 6. Ciência de Dados e Estatística

- *DataScience x Estatística*

    Estátistica fornece a base teórica e técnicas fundamentais para Ciência de Dados.

- Qual a diferença entre ***Ciência de Dados*** e ***Estatística***?

    Pontos importantes a serem lembrados é que estatística é um do componentes usados dentro da ciência de dados, por isso o estatístico não se denomina Cientista de Dados, tanto que muitos estatísticos depois de formados se especializam em programação, computação e ciência de dados.

- **Definindo Estatística**

    Estatística é a ciência que coleta, organiza, analisa e einterpreta e apresenta dados com o objetivo de auxiliar na tomada de decisões.

    Ela Utiliza métodos matemáticos para resumir informações e inferir características de uma população a partir de uma amostra, permitindo compreensão de fenômenos e a previsão de comportamentos futuros. *A análise estatística é um dos pilares da Ciência de Dados*.

- **Principais categorias da Estatística**

    A estatística pode ser dividida em *duas grandes categorias*:

        - Estatística Descritiva: É um pouco mais simples, poré continua a ser importante, é um descritivo de dados, com média, mediana e etc... por ex: num modelo de ML preciso pré descrever os dados, usamos a descritiva é para isso;

        - Estatística Inferencial: Um pouco mais avançada, você parte de uma amostra, para fazer inferência de uma população - *desclaimer: conceito de inferência na raiz é o processo de deduzir uma conclusão lógica a partir de evidências, premissas ou dados disponíveis*;

- Detalhando um pouco mais das principais categorias de estatística

    A estatística ***Descritiva***, foca em resumir e descrever os principais aspectos de um conjunto de dados, Innclui medidas como média, mediana, moda, desvio padrão, variância e a vizualização dos dados através de gráficos, tabelas e histogramas.

    A estatística ***Inferencial***, envolve fazer previsões ou inferências sobre uma população com base em uma amostra de dados, Utiliza técnicas como estimativas de intervalos de confiança, testes de hipóteses, regressão e análise variância.

- **Conceitos Fundamentais da Estatística**
    
    - População e Amostra;
    - Variáveis;
    - Correlação e Regressão;
    - Probabilidade;

Detalhes de Cada conceito da Estatística:

- ***População***: O conjunto completo de itens ou ecentos de interesse.

- ***Amostra***: Um subconjunto da população selecionado para análise.

- ***Probabilidade***: é usada para quantificar a incerteza e é a base para a estatístic
inferencial;

- *Variáveis ***Quantitativas****: Variáveis numéricas que podem representar  medidas o
contagens;

- *Variáveis ***Qualitativas****: Variáveis categóricas que descrevem características (po
exemplo: cor dos olhos, gênero)

- ***Correlação***: Medida da força e direção de duas variáveis.

- ***Regressão***: Análise que descreve a relação entre uma variável dependente e uma ou mais 
variáveis independentes.