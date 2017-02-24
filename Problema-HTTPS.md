## Problema

Quando o componente Desktop for acessado pelo sistema Web rodando em uma conexão HTTPS alguns navegadores (IE, Firefox e Safari) exigem que a conexão WebSocket (WS) seja segura (WSS).

## Soluções Possiveis

### Adicionar um Certificado Auto Assinado
* O usuário terá que adicionar a Autoridade criada em seu navegador para que a conexão seja feita
* Podemos tentar adicionar a Autoridade no navegador que o usuário irá usar

### Utilizar o certificado do Token
* Levantar o servidor WebSocket com o certificado do usuário