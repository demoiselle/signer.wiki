 | CAdES | XAdES | PAdES
------------ | ------------- | ------------- | -------------
RB | Sim | Não | Não
RT | Sim | Não | Não
RV | Sim | Não | Não
RC | Sim | Não | Não
RA | Sim | Não | Não

## Tipos

* CAdES - CMS Advanced Electronic Signatures
* XAdES - XML Advanced Electronic Signatures
* PAdES - PDF Advanced Electronic Signatures

## Perfil AD

* RB - ASSINATURA DIGITAL COM **REFERENCIA BÁSICA** NO FORMATO CMS

Este tipo de assinatura deve ser utilizado em aplicações ou processos de negócio nos quais a
assinatura digital agrega segurança à autenticação de entidades e verificação de integridade,
permitindo sua validação durante o prazo de validade dos certificados dos signatários. Uma vez que não são usados carimbos do tempo, a validação posterior só será possível se existirem referências temporais que identifiquem o momento em que ocorreu a assinatura digital.Nessas situações, deve existir legislação específica ou um acordo prévio entre as partes definindo as referências a serem utilizadas. Segundo esta PA, é permitido o emprego de múltiplas assinaturas.

* RT - ASSINATURA DIGITAL COM **REFERENCIA DO TEMPO** NO FORMATO CMS

Este tipo de assinatura deve ser utilizado em aplicações ou processos de negócios nos quais a
assinatura digital necessita de segurança em relação à irretratabilidade do momento de sua
geração. Como esse tipo de assinatura não traz, de forma autocontida, referências ou valores dos
certificados e das informações de revogação (LCRs ou respostas OCSP) necessários para sua
validação posterior, ele deve ser utilizado somente quando esses dados puderem ser obtidos por
meios externos, de forma inequívoca. Uma assinatura desse tipo pode ter sua capacidade
probante diminuída, no caso de comprometimento da chave da AC que emitiu qualquer um dos
certificados da cadeia de certificação. Segundo esta PA, é permitido o emprego de múltiplas assinaturas.

* RV - ASSINATURA DIGITAL COM **REFERENCIAS PARA VALIDAÇÃO** NO FORMATO CMS
* RC - ASSINATURA DIGITAL COM **REFERENCIAS COMPLETAS** NO FORMATO CMS
* RA - ASSINATURA DIGITAL COM **REFERENCIAS PARA ARQUIVAMENTO** NO FORMATO CMS

## Siglas

* LCR - Lista de Certificados Revogados
* AC - Autoridade Certificadora
* CMS - Cryptgraphic Message Syntax
* OCSP - Online Certificate Status Protocol
* PA - Política de Assinatura
* AD?