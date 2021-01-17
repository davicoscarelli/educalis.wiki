## Introdução 

Ultilizamos um conjunto dispositivos movidos a energia solar (nomeados por nós como "E-hubs"), conectados sem fio entre si, que criam uma rede a qual pode ser acessada por qualquer pessoa com um smartphone ou computador. Esses dispositivos tem uma engenharia bem simples e concisa, pensada em ter o mínimo de manutenção e máximo de eficiência.

<p align="center">
  <img width="600" src="https://user-images.githubusercontent.com/48040161/104849039-0ff9ed00-58be-11eb-9518-53d9f5ec3b23.gif">
</p>

A estrutura do E-hub é dividida em 3 partes principais: Computação, Transmisão/Recepção e Alimentação. Falaremos detalhadamente sobre esses tópcos a seguir.

### Computação

A parte responsável pela inteligência do sistema foi construida para receber os dados da plataforma (do E-hub mais próximo), armazenar em um Web Server local, e criar um ponto de acesso, o qual será transmitido os dados da plataforma.

Essa parte do sistema é baseada em uma placa IoT ESP32. ESP32 é uma série de microcontroladores de baixo custo e baixo consumo de energia em um chip com Wi-Fi integrado. 

<p align="center">
  <img width="600" src="https://user-images.githubusercontent.com/48040161/104848285-a9270480-58ba-11eb-8af7-4c53396d4f2a.png">
</p>

Em palavras simples, quando você configura o ESP32 como um ponto de acesso, você cria sua própria rede Wi-Fi e dispositivos Wi-Fi próximos (estações) podem se conectar a ela (como seu smartphone ou computador).

<p align="center">
  <img width="600" src="https://user-images.githubusercontent.com/48040161/104847681-fc4b8800-58b7-11eb-81d6-54685f401327.png">
</p>

### Transmisão/Recepção 

Utilizamos uma dupla de antenas externas de 2.5GHz (muito encontradas em roteadores wifi), junto ao modo Long Range 802.11 LR.
O modo 802.11 LR é um modo personalizado patenteado que pode atingir uma linha de visão de 1 km, desde que a estação e o soft-AP estejam conectados a um dispositivo ESP32. Embora esse tipo de alcance, e muito mais, possa ser feito com antenas direcionais e outros recursos de hack, esta é uma realização incrível para uma placa como essa.

<p align="center">
  <img width="350" src="https://user-images.githubusercontent.com/48040161/104848917-6286d980-58bd-11eb-9e67-ac498e76574e.png">
</p>

<p align="center">
2.5GHz External Antenna
</p>

### Alimentação

Escolhemos usar a energia solar para alimentar os E-hubs de forma a diminuir o custo de operação e tempo de instalação, tornando os E-hubs "off-grids". Pelo fato da tecnologia interna do E-hub ser de baixo consumo, apenas uma placa fotovoltalica é suficiente para manter a autonomia do dispositivo. Dessa forma, além de nos orgulhar de termos uma infraestrutura que não agride o ambiente, sua instalação se torna mais eficaz. Em algumas horas é possível instalar o sistema em uma cidade, sem dificuldades logisticas.

<p align="center">
  <img width="600" src="https://user-images.githubusercontent.com/48040161/104849328-7a5f5d00-58bf-11eb-9e04-7ccbb48ca13b.gif">
</p>

