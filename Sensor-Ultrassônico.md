# Montagem do sensor ultrassonico 

O sensor ultrassônico HC-SR04 funciona exatamente como o eco em uma caverna ou o sonar de um morcego: ele "fala", escuta e calcula quanto tempo o som demorou para voltar.

<img width="725" height="453" alt="robo tinkercad" src="https://github.com/user-attachments/assets/28887afd-d382-4536-8bab-f199b8259de4" />


## Como funciona na prática:

** Os "olhos e ouvidos" do sensor: Ele possui dois cilindros na frente. Um é o Trigger (emissor), que funciona como a boca (manda uma onda sonora), e o outro é o Echo (receptor), que funciona como o ouvido (escuta o som voltando).
** O grito invisível: O som que ele emite é um ultrassom em alta frequência (40 kHz), o que significa que é alto demais para o ouvido humano escutar.
** A batida e o retorno: Quando o microcontrolador (como um Arduino) dá o comando, o sensor dispara esse som. Se houver uma parede ou um objeto na frente, o som bate nele e rebate de volta para o sensor (criando um eco).