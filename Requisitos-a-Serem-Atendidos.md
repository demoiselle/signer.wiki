Para o desenvolvimento da nova arquitetura da ferramenta que vai permitir aplicações que rodam em navegadores de internet ter acesso ao token com o objetivo de validar e assinar documentos.

A **Applet Java** possuía as seguinte características:
* Assinatura de arquivo remoto 
* Validação assinatura de arquivo remoto
* A Applet conseguia se comunicar por Javascript com o sistema web para que ele pudesse manipular algumas informações

> Quando a operação é remota a applet fazia o download do arquivo, assinava/validava localmente e por fim fazia o upload novamente

> Lembrando que atualmente é uma solução que esta descontinuada e os navegadores mais novos não suportam mais a tecnologia.


    O **Assinador SERPRO** (http://www.serpro.gov.br/assinador-digital) possui a funcionalidade de contra-assinatura. Para a migração dessa aplicação, a nova solução deve atender aos requisitos de contra-assinatura.