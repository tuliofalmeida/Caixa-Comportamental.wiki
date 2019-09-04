## **Descrição do programa:**

O funcionamento da caixa comportamental Soinho Box (Soinho Desenvolvedores®) se baseia em ação e reação provendo recompensas ao animal a critério do operador (pressionamento de uma barra específica ou aleatoriamente por exemplo) e possibilitando, também, a aplicação de estímulos visuais no sistema. A implementação de uma câmera interna foi pensada visando melhor monitoramento e registro, em vídeo, do experimento por parte do operador além da apresentação, ao fim de cada experimento, de um relatório detalhado(formato CSV) fornecendo a identificação do animal testado, a fase a que ele foi submetido, o horário de início e fim do experimento, além dos parâmetros estabelecidos e monitoramento da interação do animal com a caixa(análise quantitativa de toques nas barras e busca por recompensa).

## **Funcionalidade do programa:**

* Determinação dos parâmetros >> Início do experimento
* Determinação de parâmetros para as atividades:
* Identificação do animal;
* Discriminação da barra ativa(esquerda/direita);
* Tempo de atividade(min/s);
* Escolha da atividade (test/omission phase)

## Rotinas:
* **Test phase:** 
Acionamento da luz geral(constante) >> liberação das barras >> ausência de feedback (visual e liberação de recompensa) da interação animal/caixa >> monitoramento constante das ações do animal (nose pokes, pressionamento das barras)

Obs: Será gerado um relatório com os dados coletados

* **Omission phase** (divisão em dois grupos):

**Grupo Yoked:** Acionamento da luz geral(constante) >> liberação das barras >> liberação de recompensa independente de acionamento de barra (média de 15-45 segundos por ciclo) >> monitoramento constante das ações do animal (nose pokes, pressionamento das barras).

**Grupo Omission:** Acionamento da luz geral(constante) >> liberação das barras >> liberação de recompensa a cada 60 segundos na ausência de pressionamento das barras, caso haja pressionamento de qualquer barra o ciclo do tempo reiniciará, não sendo liberada recompensa >> monitoramento constante das ações do animal (nose pokes, pressionamento das barras).

Obs: Será gerado um relatório com os dados coletados.

## Monitoramento:
* Número de acionamentos das barras (ativas e inativas de forma discriminada);
* Número de recompensas fornecidas;
* Número de nose pokes (busca da recompensa) via sensor infravermelho;
* Gravação em vídeo.
* Disponibilização de um relatório (formato CSV) referente a identificação do animal, fase efetuada, horário de início e término do experimento e os dados monitorados.

