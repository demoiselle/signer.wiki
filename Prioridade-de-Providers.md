Prioridade de Providers (implements ProviderCA) para tentar montar a cadeia de certificados:

1. Busca no componente
2. Busca o ZIP **ACcompactado.zip** no home do usuário (/HOME/.java/assinador)
3. Busca o HASH na infra do Serpro, caso não bata com o HASH baixa o novo ZIP **ACcompactado.zip** da infra do Serpro na pasta home do usuário
4. Busca o HASH na infra do ITI, caso não bata com o HASH baixa o novo ZIP **ACcompactado.zip** da infra do ITI na pasta home do usuário

Para cada uma das buscas o componente tenta montar a cadeia e primeiro compara o hash antes de baixar o arquivo ZIP.

# Implementação

1. ICPBrasilProviderCA
 * getResourceAsStream("icpbrasil.jks")
2. ICPBrasilOnLineProviderCA
 1. Busca o ZIP **ACcompactado.zip** no home do usuário (/HOME/.java/assinador)
3. ICPBrasilOnLineITIProviderCA

## Melhorias Futuras

* Buscar nos paths que normalmente estão instalados os Navegadores Firefox na máquina do usuário.

## Referências

* Estudar a classe CRLRepositoryFactory
 * CRL: é a blacklist de certificados

## Timeouts

* Quais são os valores de **timeout** para conectar e baixar?
 * Sugestão: 2 segundos para conectar e 10 para baixar
* Problema com timeout em implementações diferentes 
 * Some non-standard implmentation of this method may ignore the specified timeout. To see the connect timeout set, please call getConnectTimeout()

## Bibliotecas

* Considerar usar Apache HTTP Cliente Conection

## Local de Armazenamento

* Conferir o local do home do usuário em cada SO

## Requisitos

* JVM 1.7 ou superior

## Revisão de Código

* Configuration -> linha 85 (path no windows?)