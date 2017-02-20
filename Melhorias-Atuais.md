## Problema de comunicação com o Token

Existe um problema intermitente não deixa o Java acessar as informações do Token.

```console
Exception in thread "main" java.security.ProviderException: Initialization failed
	at sun.security.pkcs11.P11Signature.initialize(P11Signature.java:311)
	at sun.security.pkcs11.P11Signature.engineInitSign(P11Signature.java:392)
	at java.security.Signature$Delegate.init(Signature.java:1150)
	at java.security.Signature$Delegate.chooseProvider(Signature.java:1110)
	at java.security.Signature$Delegate.engineInitSign(Signature.java:1174)
	at java.security.Signature.initSign(Signature.java:526)
	at org.bouncycastle.operator.jcajce.JcaContentSignerBuilder.build(Unknown Source)
	at org.bouncycastle.cms.jcajce.JcaSimpleSignerInfoGeneratorBuilder$Helper.createContentSigner(Unknown Source)
	at org.bouncycastle.cms.jcajce.JcaSimpleSignerInfoGeneratorBuilder.build(Unknown Source)
	at org.demoiselle.signer.policy.impl.cades.pkcs7.impl.CAdESSigner.doSign(CAdESSigner.java:537)
	at org.demoiselle.signer.policy.impl.cades.pkcs7.impl.CAdESSigner.doAttachedSign(CAdESSigner.java:818)
	at org.demoiselle.signer.signer.examples.TesteAssinatura.ass(TesteAssinatura.java:102)
	at org.demoiselle.signer.signer.examples.TesteAssinatura.main(TesteAssinatura.java:47)
Caused by: sun.security.pkcs11.wrapper.PKCS11Exception: CKR_KEY_TYPE_INCONSISTENT
	at sun.security.pkcs11.wrapper.PKCS11.C_SignInit(Native Method)
	at sun.security.pkcs11.P11Signature.initialize(P11Signature.java:303)
	... 12 more
```

```console
Exception in thread "main" java.security.ProviderException: Initialization failed
	at sun.security.pkcs11.P11Signature.initialize(P11Signature.java:311)
	at sun.security.pkcs11.P11Signature.engineInitSign(P11Signature.java:392)
	at java.security.Signature$Delegate.init(Signature.java:1150)
	at java.security.Signature$Delegate.chooseProvider(Signature.java:1110)
	at java.security.Signature$Delegate.engineInitSign(Signature.java:1174)
	at java.security.Signature.initSign(Signature.java:526)
	at org.bouncycastle.operator.jcajce.JcaContentSignerBuilder.build(Unknown Source)
	at org.bouncycastle.cms.jcajce.JcaSimpleSignerInfoGeneratorBuilder$Helper.createContentSigner(Unknown Source)
	at org.bouncycastle.cms.jcajce.JcaSimpleSignerInfoGeneratorBuilder.build(Unknown Source)
	at org.demoiselle.signer.policy.impl.cades.pkcs7.impl.CAdESSigner.doSign(CAdESSigner.java:537)
	at org.demoiselle.signer.policy.impl.cades.pkcs7.impl.CAdESSigner.doAttachedSign(CAdESSigner.java:818)
	at org.demoiselle.signer.signer.examples.TesteAssinatura.ass(TesteAssinatura.java:103)
	at org.demoiselle.signer.signer.examples.TesteAssinatura.main(TesteAssinatura.java:47)
Caused by: sun.security.pkcs11.wrapper.PKCS11Exception: CKR_FUNCTION_FAILED
	at sun.security.pkcs11.wrapper.PKCS11.C_SignInit(Native Method)
	at sun.security.pkcs11.P11Signature.initialize(P11Signature.java:303)
	... 12 more
```
