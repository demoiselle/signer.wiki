Tecnologia | Problema | Soluções Alternativas |
------------ | ------------- | ------------- | 
Applet | Tecnologia descontinuada nos novos navegadores |
JNPL   | Dificulta muito a comunicação com a aplicação via Javascript |
WebSocket (HTTP) | A comunicação em sistemas com HTTPS é inviabilizada, pois os navegadores (exceto o Chrome) obrigam WwebSocket com segurança para comunicação |
WebSocket (HTTPS) | Como é levantado um servidor WebSocket na inicialização do aplicativo precisamos da chave privada e senha para que consigamos levantar com segurança | 1. certificado do Token / 2. certificado auto gerado/assinado / 3. certificado auto gerado/assinado e instalar nos navegadores
WebSocket (HTTP) + Web Extension | O Web Extension não é consolidado em todos os navegadores, tivemos dificuldade em portar do Chrome para o Firefox e não conseguimos para IE e Edge