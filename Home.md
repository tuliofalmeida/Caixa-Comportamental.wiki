<img align="right" hspace="20" src="https://img.shields.io/badge/ICX-v1.0.0-orange.svg?style=flat-square">

# Soinho Box - Caixa Comportamental
Repositório dedicado ao projeto **Soinho's Box** 

O Soinho's Box (Soinho Desenvolvedores®) é uma aplicação python a ser executada em um modelo Raspberry para automação de uma caixa comportamental.

<img src="https://img.shields.io/static/v1.svg?style=flat-square&label=PYTHON&message=3.7.4&color=blue"/> <img src="https://img.shields.io/static/v1.svg?style=flat-square&label=VSCODE&message=1.37.1&color=green"/> <img src="https://img.shields.io/static/v1.svg?style=flat-square&label=Git&message=2.21.0&color=inactive"/>

<br>


## Links Úteis
- [Quadro tarefas do projeto] 
- [Issues do projeto] 
- [Git - guia prático] 
- [VSCode] 
- [Git + VSCode] 
- [Python]

# Soinho
* 1.1 [Descrição e requisitos do projeto]
* 1.1.1 Training
* 1.1.2 Reactivation
* 1.2 Como executar o projeto
* 1.3 Como utilizar o projeto
* 1.4 Fluxograma

## 1.1 Descrição e requisitos do projeto

Também conhecida como câmara de condicionamento operante ou caixa de Skinner, caixas comportamentais são um tipo de aparelho fechado que possuem barras ou chaves que será manipulado por um animal com a finalidade de receber uma recompensa (seja água ou alimentos) como um tipo de reforço (Figura 1). Deste modo é possível registrar quantitativamente o nível de aprendizado de um animal em relação a um determinado parâmetro escolhido pelo pesquisador ([SCHACTER, GILBERT, WEGNER, 2011]).

![Figura 1: Ilustração de uma Caixa Comportamental. Site “Psicoativo.com” (adaptado).](https://github.com/heloisavasconc/Prog20192/blob/master/ORGP.png)

Figura 1: Ilustração de uma Caixa Comportamental. Site “Psicoativo.com” (adaptado).

Inicialmente estudado por Edward L. Thorndike (1874-1949),o condicionamento operante ou aprendizagem instrumental como era descrito por Thorndike, foi observado no comportamento de gatos, quando estes eram colocados em caixas o tempo que levavam para sair era demorado. Porém, conforme o tempo passava e o experimento se repetia, os gatos levavam menos tempo para escapar. Sugerindo assim que os erros foram diminuídos e os acertos aumentados conforme eram condicionados a repetição ([CHANCE; DELAWARE, 1999]).

Já Burrhus Frederic Skinner (1904-1990), através de suas análises obteve um maior detalhamento do condicionamento operante, conceito este criado por ele para descrever o que antes era conhecido como aprendizagem instrumental. Em seus estudos Skinner utilizou conceitos de reforçamento, punição e extinção do estímulo. Como método de observação dos animais de laboratório e suas reações aos estímulos, acabou o levando a criar pequenos ambientes fechados que posteriormente ficaram conhecidos como caixas de Skinner. Skinner acabou por definir que o condicionamento operante é um procedimento capaz de modelar uma determinada resposta no organismo através de reforço/repetições ([DEVARAKONDA; NGUYEN; KRAVITZ, 2016]; [REMINGTON; OSMANSKI; WANG, 2012]).


Reforço, de acordo com Skinner, pode ser definido como qualquer evento capaz de aumentar a frequência de determinada reação. Os reforços ainda podem ser subdivididos em dois tipos: Reforço primário e reforço secundário. Os reforços primários pode ser facilmente compreendido como a entrega de água/alimento ao animal após determinada ação considerada satisfatória ou até mesmo redução da punição. Já o reforço secundário está relacionado a aprendizagem, por exemplo: Determinado animal dentro de uma caixa de Skinner aprende que o som indica que ele deve tocar em determinada barra para que possa receber sua recompensa, cada vez mais ele irá se empenhar em tocar a barra correta ([PINEÑO, 2014]; [STEURER; AUST; HUBER, 2012]).


Ainda podem ser divididos em reforços imediatos e retardados, como os próprios termos sugerem estão relacionados ao tempo de resposta a determinado estímulo, como por exemplo, tocar a barra. Os animais que estão dentro de caixas de Skinner tendem a desenvolver comportamentos considerados indesejados como arranhar, farejar e até mesmo se movimentar de um lado para o outro enquanto espera o estímulo para que possa executar determinada função e receber seu reforço (geralmente é utilizado alimento ou bebida). Quando este animal já está adaptado e sabe que ao ouvir o som deve apertar determinada barra para receber comida/bebida, o mesmo o fará tranquilamente e espera que o reforço seja dado imediatamente, porém podemos retardar o fornecimento do reforço para assim observar qual o comportamento do animal nesta determinada situação ([ABERNATHY, 2014]; [GALLO et al., 1995]).


Além disso, podemos destacar o reforço positivo e negativo, bem como a punição. Tais reforços possuem a finalidade de ensinar e reforçar determinado comportamento animal. Porém a punição é apresentada como forma de reforço demonstrativo de qual comportamento é considerado indesejável. O reforço positivo é aquele acionado quando o animal apresenta o comportamento desejado e recebe sua recompensa. Já o reforço negativo é aquele em que é retirado do ambiente o elemento aversivo do animal para que este continue a apresentar determinado comportamento ([MANABE, 2017]; [REMINGTON; OSMANSKI; WANG, 2012]).

No caso da Soinho Box trata-se de uma caixa comportamental que se baseia em ação e reação provendo recompensas ao animal a critério do operador e possibilitando, também, a aplicação de estímulos visuais no sistema. Inicialmente ela será utilizada para a avaliação de aprendizagem de roedores através da execução de duas rotinas: Training e Reactivation. 

### 1.1.1 Training

Nessa primeira rotina de **training** (treinamento) será realizado um protocolo fixo de liberação de recompensa - Fixed Reward X (FRX). Segundo esse protocolo, o rato irá ganhar uma recompensa sempre que ele pressionar a alavanca correta. Essa rotina tem duração de 30 minutos, ou até o rato ter ganhado 60 vezes a recompensa em um tempo menor que os 30 minutos. O x, representa o número de vezes que o animal irá apertar a barra para receber a recompensa, mas sempre será um valor fixo até o final dessa rotina. Contudo o número de vezes que o animal irá precisar apertar a barra é editável de acordo com a preferência do pesquisador para que seja adaptado para diferentes tipos de treino em FRX (Ex.: 1, 3, 5, 10).

### 1.1.2 Reactivation

Para a rotina de **reactivation** (reativação) será utilizado um sistema de recompensa chamado Variable Reward (VR5), onde basicamente o animal irá ganhar uma recompensa sempre que ele apertar a barra um número variável de vezes. A quantidade de vezes que este evento aconteça deve ser 5, mas precisa ser randomicamente alterado para variar entre 3 e 7. No total, esse protocolo tem duração de 20 minutos ou até o animal receber a recompensa 20 vezes.

Além dessas duas rotinas, é possível também avaliar a Rotina de Teste, onde o usuário irá colocar o tempo limite da tarefa e qual barra está ativa, computar quantas vezes o animal tocou em qual barra específica: esquerda e direita. Ao final desse teste deve gerar um relatório quantas de vezes o animal tocou na barra ativa e quantas vezes ele foi buscar a recompensa, porém não há recompensa nesta rotina.

## 1.2 Como executar o projeto

A rotina inicialmente se dá por acender as luzes, disponibilização das alavancas e início do contador. Em sequência, o pesquisador irá inserir o código do animal, realizar a discriminação das barras, definir o limite de recompensa que esse animal irá receber  e se o número de vezes de toque na caixa será fixo ou variável. Após isso é iniciado o protocolo Training ou o protocolo Reactivation, onde em ambos é definido o tempo, o limite de recompensas e é estabelecido as respostas de luz após o toque nas alavancas. Além disso, após esse processo é iniciado a fase de omissão, onde uma recompensa é liberada a cada 30s, independente do animal tocar a alavanca ou não. Por fim, o contador finaliza o tempo de treinamento, as alavancas são retiradas e a luz geral da caixa é apagada.

## 1.3 Como utilizar o projeto
O projeto pode ser utilizado através das seguintes formas:
**Test phase:**
Ocorre o acionamento da luz geral(constante), liberação das barras e  ausência de feedback (visual e liberação de recompensa) da interação animal/caixa. Há o monitoramento constante das ações do animal ( como nose pokes e pressionamento das barras). Um relatório com os dados coletados é gerado.

**Omission phase** (divisão em dois grupos):

** Grupo Yoked: Acionamento da luz geral(constante); liberação das barras; liberação de recompensa independente de acionamento de barra (média de 15-45 segundos por ciclo) e monitoramento constante das ações do animal (nose pokes, pressionamento das barras).

**Grupo Omission: Acionamento da luz geral(constante); liberação das barrast; liberação de recompensa a cada 60 segundos na ausência de pressionamento das barras, e caso haja o pressionamento de qualquer barra o ciclo do tempo reiniciará, não sendo liberada recompensa. Também ocorre o monitoramento constante das ações do animal (nose pokes e pressionamento das barras). Um relatório com os dados coletados também é gerado.

**Monitoramento:**
o Número de acionamentos das barras (ativas e inativas de forma discriminada);
o Número de recompensas fornecidas;
o Número de nose pokes (busca da recompensa) via sensor infravermelho;
o Gravação em vídeo. É disponibilizado um relatório (formato CSV) referente a identificação do animal, fase efetuada, horário de início e término do experimento e os dados monitorados.

## 1.4 Fluxograma
![](https://github.com/heloisavasconc/Prog20192/blob/master/ORG.png)

<!-- Links -->

[Descrição e requisitos do projeto]: https://github.com/tuliofalmeida/Caixa-Comportamental/wiki/Regras-de-Negócio

[Python 3.7]: https://www.python.org/downloads/
[Git]: https://git-scm.com/
[Github]: https://github.com
[repositório soinho]: https://github.com/tuliofalmeida/Caixa-Comportamental
[Wiki]: https://github.com/tuliofalmeida/Caixa-Comportamental/wiki
[Configurar um *remote* para o *fork*]: https://help.github.com/en/articles/configuring-a-remote-for-a-fork
[Sincronizar o fork]: https://help.github.com/en/articles/syncing-a-fork
[Relizar push (Remotes e forks)]: https://help.github.com/en/articles/pushing-commits-to-a-remote-repository
[Quadro tarefas do projeto]: https://github.com/tuliofalmeida/Caixa-Comportamental/projects/1
[Issues do projeto]: https://github.com/tuliofalmeida/Caixa-Comportamental/issues
[Git - guia prático]: https://rogerdudler.github.io/git-guide/index.pt_BR.html
[VSCode]: https://code.visualstudio.com/
[Git + VSCode]: https://code.visualstudio.com/docs/editor/versioncontrol
[Python]: https://www.python.org/
[STEURER; AUST; HUBER, 2012]: https://link.springer.com/article/10.3758/s13428-012-0198-9
[SCHACTER, GILBERT, WEGNER, 2011]: https://scholar.harvard.edu/dschacter/publications/psychology-2nd-edition
[REMINGTON; OSMANSKI; WANG, 2012]: https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0047895
[PINEÑO, 2014]: https://link.springer.com/article/10.3758%2Fs13428-013-0367-5
[MANABE, 2017]: http://www.redalyc.org/pdf/593/59353652005.pdf
[GALLO et al., 1995]: https://europepmc.org/abstract/med/24897003
[DEVARAKONDA; NGUYEN; KRAVITZ, 2016]: https://link.springer.com/article/10.3758/s13428-015-0603-2
[CHANCE; DELAWARE, 1999]: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC1284753/
[ABERNATHY, 2014]: https://www.tandfonline.com/doi/full/10.1080/01608061.2014.973631