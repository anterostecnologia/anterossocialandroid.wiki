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

8. Caso seu app ainda não esteja registrado no Google Play você pode receber a mensagem a seguir, 
basta clicar em ***Use this package name***:

   ![Alt text](http://i.imgur.com/myout03.png)

9. E por fim para que seu aplicativo possa ser acessado pelos usuários você precisa torná-lo público. Para isto selecione o seu aplicativo no menu ***Meus Aplicativos*** e depois clique em ***Revisão do aplicativo*** no menu do lado esquerdo. Na tela a seguir torne o seu aplicativo público confirmando com SIM na primeira pergunta.

![Alt text](http://i.imgur.com/JjWwEy3.png)

4. Open **Dashboard**, where you can find **App ID**
![Dashboard](http://i.imgur.com/gyLjQc4.png)
5. Add **App ID** in your AndroidManifest.xml 
    ```xml
    <application>

            <meta-data
                android:name="com.facebook.sdk.ApplicationId"
                android:value="**App ID**"
            />

    </application>
    ```
6. Open **Settings** and Add your email
![Add your email](http://imgur.com/9UN7XBl.png)
7. Add platform **+ Add Platform** and choose **Android**
![Add platform](http://imgur.com/WyuFe9m.png)
8. Add your **package name** from your AndroidManifest.xml 
9. For hash key use 'keytool':
    ```
    keytool -exportcert -alias <RELEASE_KEY_ALIAS> -keystore <RELEASE_KEY_PATH> | openssl sha1 -binary | openssl base64
    ```

    Or programmatically:

    ```java
    public void printHashKey() {
       try {
          PackageInfo info = getActivity().getPackageManager().getPackageInfo("com.gorbin.androidsocialnetworksextended.asne",
          PackageManager.GET_SIGNATURES);
          for (Signature signature : info.signatures) {
             MessageDigest md = MessageDigest.getInstance("SHA");
             md.update(signature.toByteArray());
             Log.d("HASH KEY:", Base64.encodeToString(md.digest(), Base64.DEFAULT));
          }
       } catch (PackageManager.NameNotFoundException e) {
       } catch (NoSuchAlgorithmException e) {
       }
       }
    ```
![Android settings](http://imgur.com/CEWBcwf.png)
11. Open **Status & Review** and start app
![Start](http://imgur.com/iJtE5dm.png)
More detailed: [https://developers.facebook.com/docs/android/getting-started/](https://developers.facebook.com/docs/android/getting-started/)









