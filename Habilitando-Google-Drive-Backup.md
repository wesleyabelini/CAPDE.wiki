## Configurando Google Drive API

Nesta sessão é descrita os passos necessários para realizar o backup no Google Drive utilizando a ferramente CAPDE.

1. Caso não possua uma conta no Google, acesse [sign up](https://www.google.com/accounts).
2. Acessar página [Gerenciar Recursos](https://console.cloud.google.com/cloud-resource-manager?_ga=2.136305074.-2058738054.1531679527) e clique, **Criar Projeto**.
> Este passo pode ser conferido na documentação oficial do Google, [Create a Project](https://developers.google.com/drive/activity/v1/guides/project).
3. Coloque um nome para o projeto e clique, **Criar**.
4. Acesse [Google Drive API](https://console.cloud.google.com/apis/library/drive.googleapis.com) e clique, **Ativar**.
5. Acesse [Credenciais](https://console.cloud.google.com/apis/credentials) e clique, **Criar Credenciais** escolhendo a opção **Ajude-me a escolher**.
6. Na janela seguinte na questão **Qual API você usa?**, escolha a opção **Google Drive API**.
7. Na questão **De onde você chamará a API?**, escolha a opção **Outra UI (por exemplo, Windows, ferramentas CLI)**.
8. E na última questão **Que dados você acessará?**, escolha a primeira opção **Dados do Usuário**.
9. Acesse a aba [Tela de Consentimento OAuth](https://console.cloud.google.com/apis/credentials/consent) e preencha os campos **Endereço de E-Mail:** seuemail@gmail.com, **Nome do produto mostrado aos usuários:** *CAPDE*. Clique, **Salvar**.
10. Realize o download da Credencial e nomeie o arquivo como: **client_secret.json** 
> *Obs: Para o funcionamento, é necessário que o nome seja exatamente isso*.

## Configurando o arquivo client_secret.json

Abrindo o arquivo **client_secret.json** vai encontrar algo semelhante como:    
```
{
    "installed":
    {
        "client_id": "SEU_ID_CLIENTE.apps.googleusercontent.com",
        "project_id": "SEU_PROJETO_ID",
        "auth_uri": "https://accounts.google.com/o/oauth2/auth",
        "token_uri": "https://accounts.google.com/o/oauth2/token",
        "auth_provider_x509_cert_url": "https://www.googleapis.com/oauth2/v1/certs",
        "redirect_uris": [ "urn:ietf:wg:oauth:2.0:oob", "http://localhost" ],
        "client_secret": "SUA_CHAVE_SECRETA"
    }
}
```

Verifique a existência do "client_secret": "SUA_CHAVE_SECRETA". Caso não exista, você deve entrar na sua [Credencial](https://console.cloud.google.com/apis/credentials), clicar na chave que criamos no passo anterior "**Configurando Google Drive API**" e copiar o valor referente a **Chave secreta do cliente**. Ex: 1234567890_asdfghjklqwer.

Seu **client_secret.json** ficará algo como:
```
{
    "installed":
    {
        "client_id": "SEU_ID_CLIENTE.apps.googleusercontent.com",
        "project_id": "SEU_PROJETO_ID",
        "auth_uri": "https://accounts.google.com/o/oauth2/auth",
        "token_uri": "https://accounts.google.com/o/oauth2/token",
        "auth_provider_x509_cert_url": "https://www.googleapis.com/oauth2/v1/certs",
        "redirect_uris": [ "urn:ietf:wg:oauth:2.0:oob", "http://localhost" ],
        "client_secret": "1234567890_asdfghjklqwer"
    }
}
```
> **Salve o arquivo**

## Inserindo o client_secret.json no CAPDE

Caso ainda não tenha realizado o download da última versão de CAPDE, acesse [Releases](https://github.com/wesleyabelini/CAPDE/releases).

1. Após o download estar concluído, devemos descompactar o arquivo.
2. Após a extração, copiamos o arquivo **client_secret.json** dentro da pasta raiz.
>Obs: O arquivo **client_secret.json** deve ficar no mesmo local que o arquivo **CAPDE.exe**.