Regras de Negócio

Regra de Negócio        | Descrição
------------ | ---------
**RN1.0**        | **Receber o código do animal "chip"**
**RN2.0**        | **Descriminar a barra ativa e a inativa**
**RN3.0**        | **Definir a quantidade de recompensa "r"/tempo**
**RN4.0**        | **Definir a quantidade de vezes que o animal deverá tocar na barra para receber recompensa**
RN4.1        | Definir se o número de vezes que o animal precisa tocar na barra será fixa
RN4.2        | Definir se o número de vezes que o animal precisa tocar na barra será variável
**RN5.0**        | **Início da rotina**
RN5.1        | A luz precisa acender
RN5.2        | As alavancas precisam ser disponibilizadas
RN5.3        | A contagem de tempo precisa iniciar
**RN6.0**        | **Fase 01 (Training)**
RN6.1        | Estabelecer o tempo limite de recompensa
RN6.2        | Ao tocar a avalanca ativa acender a luz da alavanca e apaga a luz da caixa por 30s
RN6.3        | Se tocar a alavanca inativa nada acontece, porém, conta quantas vezes ele a tocou 
**RN7.0**        | **Fase 02 (Test)**
RN7.1        | Estabelecer o tempo e limite de recompensa
RN7.2        | Ao tocar a alavanca ativa acender a luz da alavanca e apaga a luz da caixa por 30s
RN7.3        | Se tocar a alavanca inativa nada acontece, porém, conta quantas vezes ele a tocou
**RN8.0**        | **Fase 03 (Test)**
RN8.1        | Definir o tempo
RN8.2        | Fazer a contagem do número de vezes que o animal tocou cada alavanca
RN8.3        | Fazer a contagem de quantas vezes o animal procurou a recompensa
**RN9.0**        | **Fase 04 (Omission)**
RN9.1        | Uma recompensa deve ser liberada a cada 30s independente do animal tocar a alavanca 
RN9.2        | Todas as vezes que o animal tocar qualquer alavanca recomeça a contagem 
RN9.3        | A luz geral deve estar sempre ligada durante essa fase 
**RN10.0**       | **Finalização do Treinamento**
RN10.1       | O contador finaliza o tempo de treinamento
RN10.2       | As alavancas são retiradas
RN10.3       | A luz geral da caixa é apagada




