| Sequência | Nome do Componente | Tecnologias | Justificativa | Comentários |
| --------- | ------------------ | ----------- | ----------- | ----------- |
| 1 | App | JS | - | Aplicação que utilizará o Signer |
| 2 | Lib Signer Web Extension | JS* | Biblioteca criada para facilitar a troca de mensagens entre o App e a Extensão | - |
| 3 | Web Extensions | JS | - | - |
| 4 | Lib Desktop Client | JS + WebSocket | - | - |
| 5 | Desktop Signer | Java | - | - |
| 6 | Driver | C | - | - |
| 7 | Token | - | - | - |

> * sendMessage(): colocar documentação JS