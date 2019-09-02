# 1. Regras de Negócio
**Elaboração de duas rotinas diferentes, que executem as funções da caixa comportamental de maneira controlada.**

**1.1 TRAINING:**

Nessa rotina será realizado um protocolo fixo de liberação de recompensa, chamado Fixed Reward X (FRX), no qual o rato irá ganhar uma recompensa sempre que ele pressionar a alavanca correta. Esse protocolo tem duração de 30 minutos, ou até o rato ter ganhado 60 vezes a recompensa em um tempo menor que os 30 minutos. O x, representa o número de vezes que ele irá apertar a barra para receber a recompensa, mas sempre será um valor fixo até o final dessa rotina. O cliente solicita que esse número de vezes que o animal irá precisar apertar a barra seja um número editável, no qual ele possa alterar de acordo com diferentes tipos de treino em FRX (Ex.: 1, 3, 5, 10).

**1.2 REACTIVATION:**

Nessa rotina será utilizado um sistema de recompensa chamado Variable Reward (VR5), em que o animal irá ganhar uma recompensa sempre que ele apertar a barra um número variável de vezes. O número médio de vezes deve ser 5, mas isso precisa ser randomicamente alterado para variar entre 3 e 7. Esse protocolo tem duração total de 20 minutos ou até o animal receber a recompensa 20 vezes.

**1.3 TEST:**

Rotina de teste, o usuário irá colocar o tempo limite da tarefa e qual barra esta ativa, computar quantas vezes o animal tocou na barra da esquerda e da direita. No final do teste deve gerar um relatório quantas de vezes o animal tocou na barra ativa e quantas vezes ele foi buscar a recompensa, sendo que não há recompensa nesta rotina.

**1.4 MISSION:**

O usuário irá definir o tempo limite da rotina e qual a barra ativa, irá ser liberada uma recompensa automaticamente a cada 30 segundos e quando pressionada a barra ativa a contagem irá reiniciar.

**OBS:** 
* Para acessar as Regras de Negócio(RN) detalhadamente [Clique Aqui!]
* Para acessar os Casos de Uso(CSU) detalhadamente [Clique Aqui!]


# 2.0 Descrição do Projeto:

**2.1 Procedimento de início e fim das rotinas:**

No início de cada uma delas a luz geral da caixa e as barras devem ser ativadas, permanecendo ativas durante o procedimento e deve ser iniciado a contagem. No final das rotinas as luzes e barras devem ser desligadas.

**2.2 Alavanca ATIVA/INATIVA:**

O cliente solicita que seja adicionado a função de “alavanca ativa”, que consiste em dar a recompensa apenas se o animal pressionar aquela alavanca. Esse status de alavanca ativa, para a da direita ou esquerda, deverá ser passível de alteração no inicio de cada rotina. Apesar de uma permanecer ativa e outra inativa, ambas devem registrar o número de toques do animal.

**2.3 Entrega de Recompensa:**

Toda vez que o rato pressionar a barra, deve ser alterado o funcionamento das luzes da caixa. Após o animal pressionar a barra, a luz geral da caixa deverá ser desligada e a luz “CS light” deve ser acionada e permanecer ativa por pelo menos 30 segundos. (Obs.: caso o animal pressione várias vezes nesse período de tempo, ainda não está definido qual será o comportamento do sistema de recompensa nesses casos.)

**2.4 Variáveis registradas:**

Tempo decorrido durante a sessão; O número de vezes que o rato pressiona a alavanca, discriminando se ela é a direita ou esquerda; O Número de vezes que o animal vai procurar comida (NosePoke); Qual alavanca estava “Ativa” para o treino do animal.

# 3. Relatório
Ao final do dia de experimentação, o cliente solicita que seja adicionada a função de gerar relatório em formato “.csv” contendo as seguintes informações:

* Número/Nome do animal;
* Schedule (Qual tipo de rotina);
* Horário de início e fim;
* Número de nosepokes;
* Número de vezes que a alavanca foi pressionada;
* Qual alavanca estava ativa nesta rotina.
# 4. PLUS
- 1. Construção de uma interface gráfica para editar e iniciar cada uma das rotinas e colocar os “inputs”.
- 2. Integrar uma câmera de infravermelho a esse sistema para que seja gravado um vídeo, sempre que for solicitado, de dentro da caixa do experimento. Esse arquivo deve ter uma descrição/nome associado com o mesmo da rotina que foi gerado.

[Clique Aqui!]:https://github.com/tuliofalmeida/Caixa-Comportamental/wiki/Regras-de-Neg%C3%B3cio-(RN)
[Clique Aqui!]:https://github.com/tuliofalmeida/Caixa-Comportamental/wiki/Casos-de-Uso-(CSU)