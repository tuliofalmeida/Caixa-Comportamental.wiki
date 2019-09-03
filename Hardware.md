# Caixa Comportamental

A **caixa comportamental** dispõem de alguns inputs e outputs, que são acionados diretamente a uma tensão de **28V**. Os dispositivos que podem ser controlados ou monitorados na caixa são:

 * Três **Motores de passo**, com direção unica, controlados na borda de subida. 
 * Três **Lampadas**.
 * Duas **chaves fim de curso**. 

# Raspberry Pi 3 Model B

<div align="center"> <IMG WIDTH = 250 height = 150 SRC="https://www.raspberrypi.org/homepage-9df4b/static/2efe82d07c653f3f638c0cbf54346b5d/bc3a8/67d8fcc5b2796665a45f61a2e8a5bb7f10cdd3f5_raspberry-pi-3-1-1619x1080.jpg"></div>

De acordo com as [Regras de Negócio](https://github.com/tuliofalmeida/Caixa-Comportamental/wiki/Regras-de-Negócio), estabelecida pelo cliente, foi necessário o desenvolvimento de um sistema de hardware desacoplado, e totalmente independente do sistema disponibilizado. Desta forma, resolvemos optar pelo uso do Microcomputador [Raspberry Pi 3 Model B](https://www.raspberrypi.org/products/raspberry-pi-3-model-b/). Contendo as seguintes especificações: 
 
 * **Quad Core 1.2GHz Broadcom BCM2837 64bit CPU**
 * 1GB RAM
 * BCM43438 wireless LAN and Bluetooth Low Energy (BLE) on board
 * 100 Base Ethernet
 * **40-pin extended GPIO**
 * 4 USB 2 ports
 * 4 Pole stereo output and composite video port
 * Full size HDMI
 * CSI camera port for connecting a Raspberry Pi camera
 * DSI display port for connecting a Raspberry Pi touchscreen display
 * Micro SD port for loading your operating system and storing data
 * Upgraded switched Micro USB power source up to 2.5A

Vale salientar que a escolha deste Microcomputador se deu princialmente pelo fato do mesmo possuir **40 GPIO**, um poder muito bom de processamento, **1.2GHz**, e a sua principal vantagem, a de trabalhar com sistema operacional [Linux](https://pt.wikipedia.org/wiki/Linux), que nos possibilita uma vasta opção de recursos para o desenvolvimento do sistema e da [Infraestrutura](https://github.com/tuliofalmeida/Caixa-Comportamental/wiki/Infraestrutura).

# Módulo Relé

<div align="center"> <IMG WIDTH = 250 height = 150 SRC="https://http2.mlstatic.com/modulo-rele-8-canais-5v-arduino-arm-pic-avr-dsp-eletrnico-D_NQ_NP_873215-MLB25140126133_112016-F.jpg"></div>


Para que fosse possível a desacoplação da caixa comportamental do sistema de Hardware e Software disponibilizados pelo fabricante, além da escolha Raspberry, foi necessário abstrair a forma de como os sensores, atuadores (inputs e outputs) se comportavam, para que assim, se tornasse possível a comunicação entre o GPIO do Raspberry e os demais componentes acoplados a caixa. Desta forma resolvemos optar pelo Módulo Relé de 8 Canais, que possibilita o controle chaveador de todos os componentes da caixa.

# Metodologia


  