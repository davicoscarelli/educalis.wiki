## Introdução

Você pode estar pensando: “Como a plataforma chegará dos E-hubs aos dispositivos dos usuários?” Bem, então você precisa entender o que está acontecendo nos bastidores. Assim que o usuário se conecta a rede Wi-Fi gerada pelo E-hub, automaticamente será aberta uma página web em seu dispositivo. Essa página está em um Web Server de repetição presente em cada um dos E-hubs. 

Ao conectar em nossa rede, o navegador envia uma solicitação HTTP (também conhecida como solicitação GET) para o Web Server do E-hub mais próximo. O Web Server é um local que armazena, processa e entrega páginas da web para clientes da web. O cliente Web nada mais é do que um navegador da Web em qualquer laptop ou smartphone. A comunicação entre o cliente e o servidor ocorre por meio de um protocolo especial denominado Hypertext Transfer Protocol (HTTP).

<p align="center">
  <img src="https://lastminuteengineers.com/wp-content/uploads/arduino/HTTP-Web-Server-Client-Illustration.png">
</p>

Nesse protocolo, um cliente inicia a comunicação fazendo uma solicitação para uma página da web específica usando HTTP e o servidor responde com o conteúdo dessa página da web ou uma mensagem de erro se não puder fazer isso (como o famoso erro 404). As páginas entregues por um servidor são principalmente documentos HTML.

## Descrição do Código do Web Server

O código começa incluindo a biblioteca WiFi.h. Esta biblioteca fornece métodos WiFi específicos do E-hub que estamos chamando para nos conectar à rede. Em seguida, incluímos também a biblioteca WebServer.h, que possui alguns métodos disponíveis que nos ajudarão a configurar um servidor e a lidar com as solicitações HTTP recebidas sem precisar nos preocupar com detalhes de implementação de baixo nível.
Também vamos incluir a biblioteca SD_MMC.h, que usaremos para acessar o armazenamento externo do E-hub e para obter o HTML da página.

```ssh
#include <WiFi.h>
#include <WebServer.h>

#include "SD_MMC.h"
```

Como estamos configurando o E-hub no modo Access Point (AP), ele criará uma rede sem fio. Portanto, precisamos definir seu SSID, senha, endereço IP, máscara de sub-rede IP e gateway IP.

```ssh
const char* ssid = "Educalis Wi-fi";  // SSID (Nome da rede Wi-Fi gerada pelo E-hub)
const char* password = "12345678";  // Senha da rede

/* Detalhes de IP */
IPAddress local_ip(192,168,1,1);
IPAddress gateway(192,168,1,1);
IPAddress subnet(255,255,255,0);

```

A seguir, declaramos um objeto da biblioteca WebServer, para que possamos acessar suas funções. O construtor deste objeto leva a porta (onde o servidor estará escutando) como um parâmetro. Como 80 é a porta padrão para HTTP, usaremos esse valor. Agora você pode acessar o servidor sem precisar especificar a porta no URL.

```ssh
WebServer server(80);
```
Dentro da função `Setup()`, configuramos um Soft Access Point para estabelecer uma rede Wi-Fi using SSID, senha, endereço IP, máscara de sub-rede IP e gateway IP. Também acessaremos o armazenamento externo para obter o código fonte da página. Isso é feito simplesmente chamando o método begin na variável SD_MMC (importada no início do código).

```ssh
WiFi.softAP(ssid, password);
WiFi.softAPConfig(local_ip, gateway, subnet);
delay(100);

SD_MMC.begin()
```
Para lidar com as solicitações HTTP de entrada, precisamos especificar qual código será executado quando um URL específico for atingido. Para fazer isso, usamos o método `on`. Este método leva dois parâmetros. O primeiro é um caminho de URL e o segundo é o nome da função que queremos executar quando esse URL é acessado.

Por exemplo, o código abaixo indica que quando um servidor recebe uma solicitação HTTP no caminho raiz (/), ele aciona a função `handle_OnConnect()`. Observe que o URL especificado é um caminho relativo.

```ssh
server.on("/", handle_OnConnect);
```

Não especificamos o que o servidor deve fazer se o cliente solicitar qualquer URL diferente do especificado com `server.on()`. Ele deve responder com um status HTTP 404 (Não encontrado) e uma mensagem para o usuário. Colocamos isso em uma função separada `server.onNotFound()` para dizer que ele deve executá-lo quando receber uma solicitação de um URI que não foi especificada com `server.on()`

```ssh
server.onNotFound(handle_NotFound);
```

Agora, para iniciar nosso servidor, chamamos o método begin no objeto servidor.

```ssh
server.begin();
```

Dentro da Função Loop(), para lidar com as solicitações HTTP de entrada reais, precisamos chamar o método `handleClient()` no objeto do servidor. 

```ssh
void loop() {
  server.handleClient();
}
```

Em seguida, precisamos criar uma função anexada ao URL root (/) com `server.on()`. Para responder à solicitação HTTP, usamos o método send. Embora o método possa ser chamado com um conjunto diferente de argumentos, sua forma mais simples consiste no código de resposta HTTP, o tipo de conteúdo e o conteúdo.

No nosso caso, estamos enviando o código 200 (um dos códigos de status HTTP), que corresponde à resposta **OK**. Em seguida, estamos especificando o tipo de conteúdo como `“text/html“` e, finalmente, estamos chamando a função personalizada `SendHTML()` que cria uma página HTML dinâmica contendo os materiais acadêmicos.

```ssh
void handle_OnConnect() {
  server.send(200, "text/html", SendHTML()); 
}
```

Também criaremos a função de erro 404.

```ssh
void handle_NotFound(){
  server.send(404, "text/plain", "Página não encontrada");
}
```

A função `SendHTML()` é responsável por gerar uma página web sempre que o servidor web (no E-hub) obtém uma solicitação de um cliente web. Ele simplesmente concatena o código HTML em uma grande string e retorna para a função `server.send()` que discutimos anteriormente gerarando dinamicamente o conteúdo HTML. O código HTML será importado do amarzenamento externo do E-hub. As funções `.open()` e `.read()` retornarão o código fonte da página.


```ssh
String SendHTML(){
 File source = SD_MMC.open("/Interface/index.html", FILE_READ);
 return source.read()
}
```

