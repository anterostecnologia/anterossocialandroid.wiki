1. Abra [https://developers.facebook.com/](https://developers.facebook.com/)

2. Conecte-se com seu login no facebook.

3. No menu **Meus Aplicativos** clique em ***Adicionar um novo aplicativo*** e selecione a plataforma Android na tela a seguir:
![Create new app](http://i.imgur.com/qguFDRW.png)

4. Informe o nome para sua aplicação:
![Alt text](http://i.imgur.com/L9O3q7p.png)

5. Clique em ***Criar Novo Número de Identificação de Aplicativo do Facebook***
![Alt text](http://i.imgur.com/LKsPkGO.png)

6. Informe o e-mail de contato e categoria e clique em ***Criar um ID do aplicativo***:
![Alt text](http://i.imgur.com/9HYr0qk.png)

7. Informe o nome do pacote e da activity principal configurados no ```Android Manifest``` da sua app:
![Alt text](http://i.imgur.com/I48IOrG.png)

8. Caso sua app ainda não esteja registrado no Google Play você pode receber a mensagem a seguir, 
basta clicar em ***Use this package name***:

   ![Alt text](http://i.imgur.com/myout03.png)

9. E por fim para que seu aplicativo possa ser acessado pelos usuários você precisa torná-lo público. Para isto selecione o seu aplicativo no menu ***Meus Aplicativos*** e depois clique em ***Revisão do aplicativo*** no menu do lado esquerdo. Na tela a seguir torne o seu aplicativo público confirmando com SIM na primeira pergunta.

![Alt text](http://i.imgur.com/JjWwEy3.png)

10. Nas configurações do seu aplicativo procure por APP ID:

![Alt text](http://i.imgur.com/1fI86Yk.png)

11. Adicione **App ID** no AndroidManifest.xml da sua aplicação:
    ```xml
    <application>

            <meta-data
                android:name="com.facebook.sdk.ApplicationId"
                android:value="**App ID**"
            />

    </application>
    ```

Mais informações: [https://developers.facebook.com/docs/android/getting-started/](https://developers.facebook.com/docs/android/getting-started/)








