

## Introdução



Uma rede Wi-Fi de infraestrutura tradicional é uma rede ponto-a-multiponto onde um único ponto central conhecido como ponto de acesso (AP) é conectado diretamente a todos os outros nós conhecidos como estações. O AP é responsável por arbitrar e encaminhar as transmissões entre as estações. Alguns APs também retransmitem as transmissões de/para uma rede IP externa por meio de um roteador. As redes Wi-Fi de infraestrutura tradicional sofrem a desvantagem de uma área de cobertura limitada devido ao requisito de que cada estação deve estar dentro do alcance para se conectar diretamente ao AP. Além disso, as redes Wi-Fi tradicionais são suscetíveis à sobrecarga, pois o número máximo de estações permitidas na rede é limitado pela capacidade do AP.

<p align="center">
  <img src="https://github.com/espressif/esp-idf/raw/2bfdd036b2dbd07004c8e4f2ffc87c728819b737/docs/_static/mesh-traditional-network-architecture.png">
<p align="center">Arquitetura de uma rede de Wi-Fi Tradicional</p>
</p>


A Educalis usa a tecnologia MESH Network, uma infraestrutura que se difere das redes Wi-Fi de infraestrutura tradicional porque multiplos pontos (chamados de nós) não precisam estar conectados a um nó central. Em vez disso, os nós dessa rede têm permissão para se conectar nós vizinhos. Os nós são mutuamente responsáveis por retransmitir as transmissões uns dos outros. Isso permite que a rede da Educalis tenha uma área de cobertura muito maior, pois os nós ainda podem alcançar a interconectividade sem a necessidade de estar ao alcance do nó central. Da mesma forma, nossa rede também é menos suscetível à sobrecarga, pois o número de nós permitidos na rede não é mais limitado por um único nó central.

<p align="center">
  <img src="https://github.com/espressif/esp-idf/raw/2bfdd036b2dbd07004c8e4f2ffc87c728819b737/docs/_static/mesh-esp-mesh-network-architecture.png">
<p align="center">Arquitetura da rede MESH, ultilizada pela Educalis</p>
</p>

## Topologia

A MESH Network é construída sobre o protocolo de infraestrutura Wi-Fi e pode ser considerado um protocolo de rede que combina muitas redes Wi-Fi individuais em uma única WLAN. No Wi-Fi, as estações são limitadas a uma única conexão com um AP (conexão upstream) a qualquer momento, enquanto um AP pode ser conectado simultaneamente a várias estações (conexões downstream). No entanto, a MESH Network permite que os nós atuem simultaneamente como uma estação e um AP. Portanto, um nó em uma MESH pode ter várias conexões downstream usando sua interface softAP, embora tenha simultaneamente uma única conexão upstream usando sua interface de estação. Isso naturalmente resulta em uma topologia de rede em árvore com uma hierarquia pai-filho consistindo em várias camadas.

MESH Network é uma rede de várias conexões (multi-hop), o que significa que os nós podem transmitir pacotes para outros nós na rede por meio de um ou mais conexões sem fio. Portanto, os nós na MESH Network não apenas transmitem seus próprios pacotes, mas simultaneamente servem como retransmissores para outros nós. Desde que exista um caminho entre quaisquer dois nós na camada física (por meio de uma ou mais conexões sem fio), qualquer par de nós em uma rede MESH pode se comunicar.

<p align="center">
  <img src="https://github.com/espressif/esp-idf/raw/2bfdd036b2dbd07004c8e4f2ffc87c728819b737/docs/_static/mesh-node-types.png">
<p align="center">Topologia de Árvore</p>
</p>

### Tipos de nós

**Root Node:** o Root Node é o nó superior da rede (nó inicial) e serve como a única interface entre a rede MESH e uma rede IP externa. O Root Node é conectado a um roteador Wi-Fi convencional e retransmite pacotes de/para a rede IP externa para nós dentro da rede MESH. Só pode haver um Root Node em uma rede MESH e a conexão upstream do nó raiz pode ser apenas com o roteador. Referindo-se ao diagrama acima, o nó A é o Root Node da rede.

**Leaf Nodes:** Um Leaf Node é um nó que não tem permissão para ter nenhum nó filho (sem conexões downstream). Portanto, um Leaf Node só pode transmitir ou receber seus próprios pacotes, mas não pode encaminhar os pacotes de outros nós. Se um nó estiver situado na camada máxima permitida da rede, ele será atribuído como um Leaf Node. Isso evita que o nó forme qualquer conexão downstream, garantindo assim que a rede não adicione uma camada extra. Alguns nós sem uma interface softAP (estação apenas) também serão atribuídos como Leaf Node devido ao requisito de uma interface softAP para quaisquer conexões downstream. Referindo-se ao diagrama acima, os nós L/M/N estão situados na camada máxima permitida da rede, portanto, foram atribuídos como Leaf Node.

**Intermediate Parent Nodes**: os nós conectados que não são nem o Root Node nem o Leaf Node são Intermediate Parent Nodes (IPN). Um IPN deve ter uma única conexão upstream (um único nó pai), mas pode ter zero a várias conexões downstream (zero a vários nós filhos). Portanto, um IPN pode transmitir e receber pacotes, mas também encaminhar pacotes enviados de suas conexões upstream e downstream. Referindo-se ao diagrama acima, os nós B a J são IPNs. Os IPNs sem conexões downstream, como os nós E/F/G/I/J, não são equivalentes aos Leaf Nodes, pois ainda têm permissão para formar conexões downstream no futuro.

**Idle Nodes:** os nós que ainda não se juntaram à rede são atribuídos como Idle Nodes. Os Idle Nodes tentarão formar uma conexão upstream com um IPN ou tentar se tornar o Root Node nas circunstâncias corretas. Referindo-se ao diagrama acima, os nós K e O são Idle Nodes.