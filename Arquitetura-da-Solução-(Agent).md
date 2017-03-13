# Solução HTTPS

| Seq | Componente |
| --------- | ------------------ | 
| 1 | **App** |   
|   | Aplicação que utilizará o Signer e deve utilizar a Lib Desktop Client para assinar |
| 2 | **Lib Desktop Client** | 
|   | Biblioteca para facilitar a comunicação com o WebSocket (wsS://) do Desktop |
| 3 | **Desktop Signer** |  
|   | Aplicação Desktop para comunicação com o Driver do Token | 
| 4 | **Driver** | - | 
|   | Software utilizador para acessar o token fisico
| 5 | **Token** |  - | 
|   | Token fisico do usuário que contém a chave privada

> Precisaremos colocar algum certificado válido nos navegadores para que eles confiem no WSS

# Solução Web Extension

| Seq | Componente |
| --------- | ------------------ | 
| 1 | **App** |   
|   | Aplicação que utilizará o Signer e deve utilizar a Lib Web Extension para assinar |
| 2 | **Lib Web Extension** |  
|   | Biblioteca criada para facilitar a troca de mensagens entre o App e a Extensão. Utiliza a funçao sendMessage para se comunicar com a Extensão. |
| 3 | **Web Extensions** |  
|   | Extensão criada para comunicação WebSocket sem SSL quando o sistema roda em HTTPS |
| 4 | **Lib Desktop Client** | 
|   | Biblioteca para facilitar a comunicação com o WebSocket (ws://) do Desktop |
| 5 | **Desktop Signer** |  
|   | Aplicação Desktop para comunicação com o Driver do Token | 
| 6 | **Driver** | - | 
|   | Software utilizador para acessar o token fisico
| 7 | **Token** |  - | 
|   | Token fisico do usuário que contém a chave privada