## Introdução 

Ultilizamos um conjunto dispositivos movidos a energia solar (nomeados por nós como "E-hubs"), conectados sem fio entre si, que criam uma rede a qual pode ser acessada por qualquer pessoa com um smartphone ou computador. Esses dispositivos tem uma engenharia bem simples e concisa, pensada em ter o mínimo de manutenção e máximo de eficiência.

A estrutura do E-hub é dividida em 3 partes principais: Computação, Transmisão/Recepção e Alimentação. Falaremos detalhadamente sobre esses tópcos a seguir.

### Computação

A parte responsável pela inteligência do sistema foi construida para receber os dados da plataforma (do E-hub mais próximo), armazenar em um Web Server local, e criar um ponto de acesso, o qual será transmitido os dados da plataforma.

Essa parte do sistema é baseada em uma placa IoT ESP32. ESP32 é uma série de microcontroladores de baixo custo e baixo consumo de energia em um chip com Wi-Fi integrado. Em palavras simples, quando você configura o ESP32 como um ponto de acesso, você cria sua própria rede Wi-Fi e dispositivos Wi-Fi próximos (estações) podem se conectar a ela (como seu smartphone ou computador).

<p align="center">
  <img width="500" src="https://user-images.githubusercontent.com/48040161/104847681-fc4b8800-58b7-11eb-81d6-54685f401327.png">
</p>
