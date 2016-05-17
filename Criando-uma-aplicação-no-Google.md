## Criando uma aplicação no Google

1. Abra [https://console.developers.google.com/project](https://console.developers.google.com/project)
2. Crie um novo projeto
3. Clique no menu **Visão Geral** do lado esquerdo
4. Procure e habilite **Google+ API**
5. Abra **Credenciais**
6. Selecione **Criar credenciais -> ID do cliente OAuth**
7. Em tipo de aplicação selecione **Android**
8. Informe o nome para o cliente
8. Informe o nome do pacote que consta dentro do manifesto da sua aplicação
9. Gere a chave SHA1 usando `keytool` e informe no campo da chave
```
keytool -exportcert -alias androiddebugkey -keystore path-to-debug-or-production-keystore -list -v
```

Observação: A chave SHA1 deve ser gerada com o java keystore usado para assinar a app no modo debug ou release.



Mais detalhes em: [https://developers.google.com/console/help/new/#installedapplications](https://developers.google.com/console/help/new/#installedapplications)