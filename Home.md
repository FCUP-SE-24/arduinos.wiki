# Configuração Arduíno

Esta configuração foi desenvolvida no âmbito da unidade curricular de Sistemas Embutidos lecionada na Faculdade de Ciências da Universidade do Porto.

O Arduino foi a componente de hardware escolhida para exercer o papel de microcontrolador. O Arduino inclui essencialmente três funções distintas: estabelecer a comunicação à rede onde se encontra o Raspberry Pi, receber dados do sensor e acionar o motor.

## Conexão Arduino e Raspberry Pi

Para que seja possível a troca de informações à distância entre o Arduino e o Raspberry Pi, é essencial que ambos estejam conectados a uma rede local compartilhada, permitindo o envio e a recepção dos dados.

Foi instalado um Wi-fi Shield no Arduino por este não possuir um módulo Wi-Fi integrado. Assim o Arduino e o Raspberry Pi conseguem-se conectar através de uma socket para comunicarem se estiverem ligados à mesma rede.

## Conexão Arduino e Sensor

Foi utilizado um Force Resistence Sensor para demonstrar a obtenção de dados do sensor e a receção desses dados na aplicação móvel.

Para o funcionamento desse sensor, é necessária a utilização de uma breadboard. A breadboard desempenha a função de fornecer energia ao sensor e permitir a leitura dos seus valores. Para isso, conectamos os pinos de 3.3V e GND do Arduino à breadboard, responsáveis pelo fornecimento de energia. Cada um desses pinos está conectado à mesma linha da breadboard que as respetivas extremidades do sensor. Além disso, o pino analógico A0, responsável pela leitura dos valores, é conectado na mesma linha que o GND, devido à diferença de potêncial entre esses dois pontos, e tornando possível o enviou de dados do sensor para o Arduino.

## Conexão Arduino e Motor

Foi utilizado um Stepper Motor with Driver para realizar o processo da dispensa de comida.

O código desenvolvido para o funcionamento do motor tem um funcionamento simples. O motor reage a mensagens/comandos recebidos no Arduino, vindas do Raspberry Pi, que indicam a ativação ou desativação do motor. O motor responde a este comandos continuamente e de forma instantânea, o que está, de acordo, com os requisitos definidos no planeamento, já que o motor deveria responder aos comandos de ativação/desativação em tempo real. A resposta do motor a estas mensagens consiste na sua ativação ou desativação. O motor faz uma rotação completa, de 360 graus, a uma velocidade moderada e que foi adaptada para melhor concretizar o objetivo pretendido, que é a dispensação de comida, de forma controlada.

A conexão do motor ao Arduino foi feita usando conector e os pinos digitais destas componentes. Em particular, o conversor HX711 conecta o seu pino GND ao pino GND do Arduino, o pino VCC é conectado ao pino de 5V no Arduino. Os pinos responsáveis pela movimentação no motor, IN1, IN2, IN3 e IN4, são conectados, respetivamente aos pinos digitais 2, 3, 4 e 5 do Arduino. Desta forma, é possível estabelecer corretamente a conexão entre o motor e o Arduino e possibilitar a rotação correta do motor.

## Utilização

O código da configuração do Arduino é instalado no próprio Arduino através do Arduino IDE. Depois da instalação da configuração, para o Arduino ficar ativo, basta ligá-lo a uma fonte de energia e este irá correr a configuração automáticamente. Este processo é o último passo para o funcionamento do sistema (excluindo a aplicação móvel), ou seja, deve ser realizado após a ativação dos servidores do Raspberry Pi e Cloud.