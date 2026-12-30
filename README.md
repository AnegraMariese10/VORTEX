# VORTEX
Um framework para o descarregamento (offloading) de objetos detectados por veículos autônomos em um continuum de computação edge-cloud via redes LTE/4G e NR/5G, projetado para ser executado no ambiente de simulação integrado: OMNeT++ 5.6.2 como núcleo de eventos discretos, Simu5G 1.1.0 para modelagem da pilha 5G, INET 4.2.2 para os protocolos de rede, Veins 5.2 para acoplamento entre rede e mobilidade, e SUMO 1.8.0 para geração do tráfego veicular.

## Descrição

O VORTEX é uma heurística online e totalmente distribuída, projetada para aproximar o objetivo de otimização da primeira etapa, ou seja, maximizar o número de objetos descarregados durante seu tempo de vida útil. O VORTEX opera com informações incompletas e depende exclusivamente de parâmetros disponíveis localmente, como tamanho do objeto, tempo de vida útil restante, taxa de uplink instantânea e capacidade de armazenamento anunciada pelo nó de borda. O algoritmo toma decisões de descarregamento em nível de objeto em tempo real, possibilitando a implantação prática em cenários veiculares altamente dinâmicos.

## Cenário de Descarregamento Hierárquico

![Diagrama do VORTEX](https://github.com/AnegraMariese10/VORTEX/blob/main/vortex-overview.jpg)


A Figura ilustra o cenário de comunicação hierárquico considerado pelo VORTEX.  A arquitetura é composta por quatro camadas: veículos, estações base, nós de borda e uma nuvem centralizada. Os veículos descarregam os objetos detectados para uma estação base selecionada usando conectividade 4G/LTE ou 5G/NR. Cada estação base está conectada a um nó de borda por meio de um link de backhaul, enquanto os nós de borda estão conectados à nuvem através da rede central.

Após receber um objeto, a estação base o encaminha para o nó de borda associado. Antes de armazenar o objeto, o nó de borda verifica se já existe uma versão anterior do mesmo objeto, com base no tipo de objeto e na posição espacial aproximada. Se existir um registro anterior, a informação desatualizada é encaminhada para a nuvem e substituída pela observação mais recente. Esse mecanismo impede que dados obsoletos persistam na borda e garante que a percepção cooperativa seja suportada por informações atualizadas. Objetos cujo tempo de vida útil expirou são sistematicamente encaminhados para a nuvem, que se presume fornecer capacidade de armazenamento virtualmente ilimitada.

O nó de borda também atua na percepção colaborativa. Ela explora o seu cache para identificar objetos não detectados localmente por veículos próximos e os encaminhando, expandindo seu campo perceptivo e contribuindo para uma visão mais abrangente do ambiente. 

Sob a perspectiva do processamento da informação, o fluxo operacional do VORTEX apresenta uma analogia conceitual com a arquitetura medalhão: os fluxos sensoriais representam os dados brutos (Bronze), os objetos detectados e caracterizados representam os dados processados (Silver), e as informações atualizadas e selecionadas para a percepção colaborativa representam dados orientados à aplicação (Gold). No ambiente de simulação, as detecções são representadas por objetos gerados sinteticamente.

## Stack Tecnológica

| Tecnologia | Aplicação |
|---|---|
| C++ | Desenvolvimento e implementação da heurística de escalonamento |
| OMNeT++ 5.6.2 | Simulação de eventos discretos |
| Simu5G 1.1.0 | Modelagem das redes veiculares heterogêneas |
| INET 4.2.2 | Modelagem dos protocolos de comunicação |
| Veins 5.2 | Integração entre comunicação e mobilidade veicular |
| SUMO 1.8.0 | Simulação do tráfego e da mobilidade veicular |
| LaTeX / Overleaf | Documentação e redação científica |
| Git / GitHub | Versionamento e disponibilização dos artefatos |
| Python | Engenharia de dados, processamento numérico e análise estatística |
| Google Colab | Ambiente de desenvolvimento e execução das análises computacionais |
| Google Drive | Armazenamento e organização dos dados e notebooks experimentais |
| Pandas | Manipulação, integração e transformação dos dados |
| NumPy | Processamento numérico e operações matriciais |
| SciPy | Métodos estatísticos e computação científica |
| Pingouin | Análise estatística |
| Statsmodels | Modelagem estatística e análise inferencial |
| scikit-posthocs | Testes de comparações múltiplas |
| Matplotlib | Visualização científica de dados |
| Seaborn | Visualização estatística |
| Plotly Express | Visualizações interativas |
| Statannot | Anotações de significância estatística em gráficos |

## Workflow de Pesquisa e Desenvolvimento

O desenvolvimento do VORTEX foi organizado como um workflow científico e computacional iterativo, integrando investigação bibliográfica, modelagem matemática, desenvolvimento de software, simulação computacional, engenharia de dados, análise estatística e validação experimental.

A concepção da proposta, a pesquisa bibliográfica inicial, as decisões metodológicas e a redação original do manuscrito foram conduzidas pela investigadora. Ferramentas de inteligência artificial generativa foram utilizadas como apoio ao desenvolvimento computacional, à elaboração e revisão de códigos, ao tratamento dos dados, à análise estatística e ao aprimoramento da documentação.

O processo de desenvolvimento foi estruturado nas seguintes etapas:

1. Revisão bibliográfica e identificação das lacunas de investigação.
2. Modelagem matemática do problema de descarregamento.
3. Desenvolvimento da heurística de escalonamento.
4. Implementação e integração ao ambiente de simulação.
5. Execução das simulações e coleta dos registros experimentais.
6. Extração, transformação e integração dos dados.
7. Análise estatística descritiva e inferencial.
8. Visualização e interpretação dos resultados.
9. Validação científica e documentação dos artefatos.

## Orquestração do Desenvolvimento Assistido por Inteligência Artificial

O VORTEX foi desenvolvido segundo uma abordagem de colaboração humano–IA (Human-in-the-Loop), na qual a investigadora conduziu a orquestração das etapas de pesquisa e desenvolvimento, utilizando inteligência artificial generativa como ferramenta de apoio técnico e científico.

O workflow foi organizado em ciclos iterativos de definição do problema, implementação, execução, avaliação dos resultados, revisão e refinamento da solução.

| Etapa | Atividade |
|---|---|
| Planejamento | Definição dos objetivos, requisitos e critérios de avaliação |
| Gerenciamento de contexto | Continuidade das informações técnicas e decisões metodológicas |
| Desenvolvimento assistido | Implementação, revisão e aprimoramento de códigos |
| Depuração | Identificação e correção de erros computacionais |
| Validação experimental | Execução das simulações e verificação dos resultados |
| Análise de dados | Desenvolvimento e revisão dos procedimentos analíticos |
| Refinamento | Ajuste da solução a partir das evidências experimentais |
| Documentação | Organização dos artefatos técnicos e científicos |

A orquestração dessas atividades foi conduzida pela investigadora, com supervisão humana sobre as decisões e os resultados produzidos com auxílio da IA. Esse processo não pressupõe a execução autônoma de agentes ou a automatização integral do desenvolvimento.

## Pipeline de Engenharia de Dados

Os dados experimentais resultantes das simulações do VORTEX foram submetidos a um processo de extração, transformação e carregamento (ETL), visando à preparação dos conjuntos de dados utilizados nas análises estatísticas.

O workflow de tratamento e análise dos dados pode ser representado por uma organização lógica inspirada na arquitetura medalhão, estruturada em três camadas: Bronze, Silver e Gold.

```mermaid
flowchart LR
    A["BRONZE<br/>Registros das simulações VORTEX<br/>Objetos, veículos e descarregamentos"]

    B["SILVER<br/>Tratamento e integração<br/>Algoritmos, cenários e destinos Edge/Cloud"]

    C["GOLD<br/>Indicadores de desempenho<br/>Latência, IC 95%, Kruskal-Wallis e Dunn"]

    A --> B --> C

    style A fill:#CD7F32,stroke:#8B4513,color:#000
    style B fill:#D1D5DB,stroke:#6B7280,color:#000
    style C fill:#FFD700,stroke:#B8860B,color:#000
```

### Bronze — Dados Brutos do VORTEX

A camada Bronze compreende os registros experimentais originais produzidos durante as simulações, representando as diferentes etapas do ciclo de vida dos objetos no contínuo veículo–Edge–Cloud.

- Registros dos objetos gerados aleatoriamente, representando as detecções realizadas pelos veículos autônomos.
- Registros do processo de descarregamento (offloading) dos objetos dos veículos para a Edge.
- Registros de recepção e gerenciamento dos objetos na Edge.
- Registros de encaminhamento dos objetos da Edge para a Cloud.
- Registros de envio dos objetos da Edge aos veículos destinatários para percepção colaborativa.
- Informações sobre mobilidade veicular, cenários experimentais, algoritmos e replicações.

Esses registros constituem as fontes primárias de dados utilizadas nas etapas posteriores de integração, tratamento e análise.


### Silver — Dados Tratados e Integrados

- Extração e processamento dos registros experimentais em Python.
- Padronização dos atributos e das unidades de medida.
- Verificação da consistência dos registros experimentais.
- Integração dos dados por algoritmo, cenário e replicação.
- Estratificação dos objetos conforme o destino do descarregamento: Edge ou Cloud.
- Preparação dos conjuntos de dados para análise comparativa.

### Gold — Indicadores e Resultados do VORTEX

- Indicadores de desempenho do descarregamento veicular.
- Distribuições e medianas das latências de descarregamento.
- Intervalos de confiança de 95%.
- Teste de Kruskal-Wallis e pós-teste de Dunn.
- Comparação estatística das estratégias de escalonamento.
- Construção de gráficos e tabelas científicas.
  
Essa organização representa as etapas lógicas do processamento dos dados, favorecendo a rastreabilidade entre os registros originais, os dados tratados e os resultados científicos, sem pressupor a utilização de uma infraestrutura Data Lakehouse.

## Controle de Qualidade e Validação

A qualidade dos artefatos computacionais e científicos foi avaliada por meio de procedimentos iterativos de revisão e validação, incluindo:

- Revisão crítica dos códigos computacionais.
- Verificação da correspondência entre a formulação matemática e a implementação.
- Execução de simulações em diferentes cenários experimentais.
- Verificação da consistência dos registros e indicadores de desempenho.
- Comparação estatística entre os algoritmos avaliados.
- Interpretação crítica dos resultados experimentais.
- Revisão e validação humana da documentação científica.

A responsabilidade pela concepção da proposta, pelas decisões metodológicas, pela avaliação científica dos resultados e pelas conclusões permaneceu sob supervisão humana.


## Resultados


 A Figura abaixo apresenta a latência mediana (com IC de 95%) e o resultado do teste de Dunn, em dois painéis: à esquerda, dos objetos descarregados na borda; à direita, dos objetos descarregados na nuvem. A mediana foi adotada por se tratar de uma medida robusta à assimetria e à presença de valores extremos, comuns em métricas de latência. 

 ![Latência do VORTEX](https://github.com/AnegraMariese10/VORTEX/blob/main/latenciaMediana.png)
 

Considerando os objetos descarregados na borda, o VORTEX apresenta a menor latência mediana, com diferenças estatisticamente significativas em relação aos demais algoritmos ao nível de 5% (teste de Kruskal--Wallis seguido do pós-teste de Dunn). No gráfico da nuvem, as diferenças tornam-se ainda mais evidentes: o VORTEX mantém latência mediana significativamente inferior aos demais algoritmos ao nível de 5%, o que é consistente com a política de priorização de objetos com maior criticidade temporal e com a consequente redução de espera dos objetos que acabam sendo encaminhadas para a nuvem. 

## Evolução da Pesquisa e Próximos Passos

O VORTEX integra uma linha de investigação voltada ao gerenciamento inteligente de objetos em redes veiculares heterogêneas, considerando o contínuo veículo–Edge–Cloud.

### Projetos Relacionados

- **VORTEX:** descarregamento adaptativo de objetos detectados por veículos autônomos.
- **[REVOS-CP](https://github.com/AnegraMariese10/REVOSCP):** escalonamento adaptativo de objetos na Edge para percepção colaborativa veicular.
- **REVOS-AI (em desenvolvimento):** investigação de técnicas de aprendizado de máquina aplicadas às decisões de escalonamento na percepção colaborativa.

### Perspectivas Futuras

- Aprendizado de máquina aplicado à seleção de objetos.
- Otimização matemática como referência para o treinamento de modelos.
- Automação dos pipelines de experimentação e análise de dados.
- Orquestração de agentes de inteligência artificial.
- Investigação da aplicabilidade das propostas em redes 6G.
- Aprimoramento da documentação e da reprodutibilidade científica.



