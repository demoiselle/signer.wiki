## Problema de comunicação com o Token

Existe um problema intermitente não deixa o Java acessar as informações do Token.

```console
Caused by: sun.security.pkcs11.wrapper.PKCS11Exception: CKR_KEY_TYPE_INCONSISTENT
	at sun.security.pkcs11.wrapper.PKCS11.C_SignInit(Native Method)
	at sun.security.pkcs11.P11Signature.initialize(P11Signature.java:303)
	... 12 more
```
