Tecnologia | Problema | Soluções Alternativas |
------------ | ------------- | ------------- | 
Aplicação Desktop | Tecnologia descontinuada nos novos navegadores |
Aplicação Desktop + REST   | Dificulta muito a comunicação com a aplicação (Não comunica com o Javascript) |
Aplicação Desktop + WebSocket (HTTP) | A comunicação em sistemas com HTTPS é inviabilizada, pois os navegadores (exceto o Chrome) obrigam WwebSocket com segurança para comunicação |
Aplicação Desktop + WebSocket (HTTPS) | Como é levantado um servidor WebSocket na inicialização do aplicativo precisamos da chave privada e senha para que consigamos levantar com segurança | 1. certificado do Token / 2. certificado auto assinado / 3. certificado auto assinado e instalar nos navegadores
Aplicação Desktop + WebSocket (HTTP) + Web Extension | O Web Extension não é consolidado em todos os navegadores, tivemos dificuldade em portar do Chrome para o Firefox e não conseguimos para IE e Edge

> Mais informações sobre o problema do HTTPS podem ser vistas [aqui](/demoiselle/signer/wiki/Problema-HTTPS).