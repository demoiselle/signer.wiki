## Problema

Quando o componente Desktop for acessado pelo sistema Web rodando em uma conexão HTTPS alguns navegadores (IE, Firefox e Safari) exigem que a conexão WebSocket (WS) seja segura (WSS).

## Soluções Possiveis

### Adicionar um Certificado Auto Assinado
* O usuário terá que adicionar a Autoridade criada em seu navegador para que a conexão seja feita
* Podemos tentar adicionar a Autoridade no navegador que o usuário irá usar

### Utilizar o certificado do Token
* Levantar o servidor WebSocket com o certificado do usuário

#### Problema
* Não conseguimos fazer o cert do usuário ser usado no SSL.

### Implementar WebExtension
* Implementar a leitura e escrita de 'stdio' e 'stdout' como WebSocket faz atualmente
* Registrar um Add-On nos browsers

#### Página dos principais browsers suportados
* Chrome - https://developer.chrome.com/extensions/messaging#native-messaging
* Mozilla Firefox - https://developer.mozilla.org/en-US/Add-ons/WebExtensions/Native_messaging
* MS Edge - https://docs.microsoft.com/en-us/microsoft-edge/extensions/api-support/extension-api-roadmap
* MacOS Safari - spec própria - https://developer.apple.com/library/content/documentation/Tools/Conceptual/SafariExtensionGuide/CommunicatingwithyourOSXApplication/CommunicatingwithyourOSXApplication.html
* Opera - baseado no Chrome - https://dev.opera.com/extensions/message-passing/

#### Projetos que já usam
* https://blog.goranrakic.com/2016/12/citanje-licne-karte-bez-java-apleta.html
* https://github.com/ulymarins/chrome-native-messaging-java


## Gerar uma autoridade certificadora POR CLIENTE (COMPUTADOR)

* Gera a autoridade (A principio deverá ser instalado manualmente no navegador do usuário)
* Gera o certificado para o SSL

## Links uteis sobre o assunto
* https://github.com/letsencrypt/boulder/issues/137#issuecomment-112236543
* http://stackoverflow.com/questions/6793174/third-party-signed-ssl-certificate-for-localhost-127-0-0-1
* https://bugzilla.mozilla.org/show_bug.cgi?id=917829