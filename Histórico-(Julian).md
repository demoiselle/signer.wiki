Tecnologias | Problema | Soluções Alternativas |
------------ | ------------- | ------------- | 
Applet <-> Navegador | Tecnologia descontinuada nos novos navegadores |
JNLP <-> REST (Servidor)   | Dificulta muito a comunicação com a aplicação (Não comunica com o Javascript) |
JAR <-> WebSocket (HTTP) <-> Navegador | A comunicação em sistemas com HTTPS é inviabilizada, pois os navegadores (exceto o Chrome) obrigam que o WebSocket tenha segurança na comunicação (WSS) |
JAR <-> WebSocket (HTTPS) <-> Navegador | Como é levantado um servidor WebSocket na inicialização do aplicativo precisamos da chave privada e senha para que consigamos levantar com segurança | Alternativas: 1. certificado do Token / 2. certificado auto assinado / 3. certificado auto assinado e instalar nos navegadores
JAR <-> WebSocket (HTTP) <-> Web Extension <-> Navegador | O Web Extension não é consolidado em todos os navegadores, tivemos dificuldade em portar do Chrome para o Firefox e não conseguimos para IE e Edge

> Mais informações sobre o problema do HTTPS podem ser vistas [aqui](/demoiselle/signer/wiki/Problema-HTTPS).