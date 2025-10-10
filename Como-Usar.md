Esta página apresenta um guia completo para a utilização o Mock OPIN, tanto em sua versão hospedada quanto local. Incluindo: informações sobre usuários de teste, instruções sobre onde encontrar o Mock OPIN e suas URIs disponíveis e instruções detalhadas para execução da versão hospedada e local.

## Usuários Mock OPIN

O Mock OPIN possui alguns usuários já cadastrados em seu ambiente. Na hora da solicitação de consentimento, para que o cliente possa obter dados do Mock OPIN, é necessário utilizar uma das credenciais disponíveis abaixo:

1. Usuário 1 – Pessoa Física
- Usuário: usuario1@seguradoramodelo.com.br
- Senha: P@ssword01
- CPF: 76109277673

2. Usuário 2 – Pessoa Física
- Usuário: usuario2@iniciadoramodelo.com.br
- Senha: P@ssword01
- CPF: 08116143018

3. Usuário 3 – Pessoa Física
- Usuário: usuario3@seguradoramodelo.com.br
- Senha: P@ssword01
- CPF: 10117409073

4. Usuário 4 – Pessoa Física
- Usuário: usuario4@iniciadoramodelo.com.br
- Senha: P@ssword01
- CPF: 87517400444


## Onde encontrar o Mock OPIN

O Mock OPIN está disponível como um projeto open source neste repositório e também está deployado para uso geral. O servidor Mock OPIN está devidamente registrado no Sandbox Directory, juntamente com informações essenciais para teste, como seu endpoint well-known e as URLs de recursos.

## Obtenção dos URIs do Mock OPIN
O Mock OPIN está registrado sob a organização OPEN INSURANCE BRASIL - PEERS, que tem os seguintes identificadores:

```
"OrganisationId": "4b75db2e-a0c0-4359-a077-684e88fa695c",
"OrganisationName": "OPEN INSURANCE BRASIL - PEERS",
```

Você pode procurá-lo no Diretório Sandbox usando seu `CustomerFriendlyName` ou seu `AuthorisationServerId`:

```
"CustomerFriendlyName": "Mock Insurance - sandbox",
"AuthorisationServerId": "2597c75c-01d4-414e-84ba-e61384c67382"
```

<img width="700" alt="image" src="https://github.com/user-attachments/assets/06e9a4fa-e88f-45a5-8400-0ef97ca4886d" />

No Authorisation Server, é possível obter o endpoint well-known, registrado como “OpenID Discovery Document URI” e todos os recursos que o Mock OPIN suporta atualmente, conforme mostrado abaixo:

<img width="700" alt="image" src="https://github.com/user-attachments/assets/5d9d0a9e-0c6f-479e-a401-d8524c45d2df" />

## 1. Utilizando a Versão Hospedada

Essa versão trata-se do Mock OPIN com estrutura hospedada pelo ecossistema, com APIs acessíveis por meio das informações disponíveis no diretório citadas acima. O Mock OPIN está disponível em ambiente hospedado para facilitar testes rápidos e sem necessidade de configuração local.

### Passo a Passo:

1. **Verifique se a API e a versão que você deseja consultar estão disponíveis no Mock OPIN** através da consulta aos URLs de recursos disponíveis no do Mock OPIN no Diretório Sandbox ou através da consulta à página [APIs Disponíveis](https://github.com/br-openinsurance/MockOPIN/wiki/APIs-Dispon%C3%ADveis).

2. **Escolha por onde irá consultar os endpoints simulados disponíveis.** Por exemplo: usando ferramentas de API como [Postman](https://www.postman.com/) ou via [Motor de Conformidade](https://web.conformance.directory.opinbrasil.com.br/) ou de outro modo.

3. **Para uso via Motor de Conformidade,** disponibilizamos uma configuração totalmente pronta para rodar os testes e o seguinte passo a passo:
   1. Abra o Motor de Conformidade
   2. Clique em _"Create a new test plan"_
   3. Selecione o plano de testes desejado
   4. Copie a configuração a seguir:
      <details>
      <summary><strong>Configuração JSON para APIs da Fase 2 e da Fase 3 (Utilizando o Usuário 1)</strong></summary>

      ```
      {
         "alias": "opin",
         "client": {
            "client_id": "4Dm7aC1PFcbrvH0iaTLng",
            "jwks": {
                  "keys": [
                     {
                        "kty": "RSA",
                        "alg": "PS256",
                        "use": "sig",
                        "kid": "ngmMFmT_mltEJMBeJqIPH0v087wRrifAJhNSP6oRThQ",
                        "n": "okjsHGUp-PU8SWlZnc_Ib529glptkZPanJ7yLg1TBKFY4kd-A6saOCe4spHtox6yFHdE51r2UhkoNBUijP0bhnhumY7Y0vVx8uiH7NFvCk-0tYEWkHAqo8grnnNhlpj5M0MkO3p7eWxQUWPpkOxcH1IYCa4EWhgveBlURCd_pQ40Dy8en2zCZNx32u0aTdM0Nu0NMpXOG9s_dLxMKMsXgdMYoKMCGqBA_1jhC55wyNSHSU3LQHGVQpNIX_8kwLIZy9kUxExEtZ8ODWYZewFK9tZDTdAutnTdViDa8XuLPbTnqkxUVgBomp7d1BDuFjkJD36ABOLRBuvRf-LJgpkf1w",
                        "e": "AQAB",
                        "d": "KmQAAP7P8u8kO0zgkt92zOkYWpeCbXeAsE64lhz25Yu76wefvBeStr5xeXuy5lwbSktJXWGeXB2kKc6ngsqOyRZmVYhBzQE-LaRd9RdT-Q6O9qZsnXgfOz8LXc1n3W3CEojkSwEYhcQsSsZdeXS0L55DFyw0iNAufiGnqFHk_tkHNPyssXBXW4lmAmVMyzc8NgcbSuWMNU5cnk8Qarjw0818YTi5WusDHtu3ZsOENRisPdNCQ73rGt6PYxSOOr1Y45v61Tyu9syagUtJLNDzZ9Holyqww0oN4wxZM4lW72FxnohoDxasQZHpkodeTEgkWzR92svbrqSER7zaxUW8IQ",
                        "p": "2mnH-0pI895XQZbwnyTyPgZjrQ6gVa_NOBGgQiuHxKQ0YupghiOx4rbZIj8AD7ocR89mCM7ZhPEuN6-4xE55_1d7_NmpIt7_omaLW9nwi16igJuwEqFAdXGIDcDYZpbrsrx8MnP9qL0FnY2uuiJbAA9pYj462tvIG3GN8ymDxlE",
                        "q": "vjZmaPjqyiVOnwW-ExndRs2vWrJ1lLuDOcH0Fe0ISp1m9UGpIsS5fWebJwHuca1mYkgwtFtekT2lNvJX2n9a7-VMn07h0SN6gla34_wqCFW9xCUtrJXEqnPLU-21mr-iU3NiD53PE-d-6imRXvN0_No0tqmxuDDoqIxwC9ZJcac",
                        "dp": "FfSkQcKJ6tni85j0v0q7fzitNGxP-c0eWBCNh5lQoJfRHFBrO5DDBQNUeHjUzL_sr9tNan1AqHiGKNrlO_aXlO96a0SGGBdKo0yjnawe3iO5OixsWrMTA7tR7fAA0O9C6kjAQ2IdkaTOt7PSaKujcjIaaeHPkMifKQMVPehicsE",
                        "dq": "RqTFnC72ZGU-sejcExQEDovNmI23BaouroDOOmZyMeQLnQLp4jPWADE-elpJSIbyA4Z0MEfO83pFpgaTgl7SU06CCpitXZMjqMy0N0QsCDRv6i00rWhiRjwDRASA8hxCGWQ9AzfE9MuBY05U40LgLBiOg1i63IGtpwuhgYPwevk",
                        "qi": "2CmsncGUyMGex0qhlha3st3o_4If-e39rGWsAeccxpmCHHxNGS17ZH1KGp5IoiNT45KqGfYgDQq-1Vr9BZZpri8hvtRLdlkXnDhn4NpT7USl9L34cC8yQ5_uAEe5shGiPMyZpnh6JBhMI_AZD8l8h4QNojIsI0f1M8_dOaa3wCI"
                     },
                     {
                        "kty": "RSA",
                        "use": "enc",
                        "alg": "RSA-OAEP",
                        "kid": "6d1fa36d4e1f14739928edb6816a0d96aa48e9dcf1b44f810b627bf09d9550eb",
                        "d": "BCQ11Q6H0VK6hGLfYEtv8XfQ5cnB6sVQiMiJN24JCUJi1LsXr9bnorND6uilPdLwjksTGkCiy25QKsLgUb6zXlAvCxUNQMj5T57bgRJUm6e6WzMTNLcJ8J-EF3yI5n7UYiVcEu_6hfflwi1XwJdy7Lo3jHbguhDrlXdHr_w9c8xlkYp0cV0L19in_hevmsuwCrh9-zVa3toafKfHuSuFt511ugpWA056iLf2Y_ef0TUMZhM32UDauh56VqNQ0CkZaQiTRQq1MfrbeaVlmcqmBH26n_C1nVEaLHhc51W2y0hnwzfmp_IZGdyLM6Pu9ZfbRZCXwSSNLJyXeJngwNsYYQ",
                        "n": "t8NU-aZenBYoZ4rKpSVOU4AmaM0qNZjsxylsqx1fYSKB1xULbXhekQ4ld91cdpXRaofIEqx3QjqDkOgYX4FRz7z8O6PZfmSLdK0sL3ZTMXSmNJeOQ0rQ-HPnj8tgX6DS7nMgHdImH0V0qQI9sSwdJifplf_cHLXuCoyXtGsEVv1Dr_FLO5cXabB8SZsOIB6PZPHFQU6H44v15y5VkLeWHW1HxTMauGz9nmrAjqndW4skQRmDEgGHuhDwHWkFb2LCnHjPci6kBQxvRBF1q5hKFT0J8dRF2EMY-D5k4o_AjW-vQhHiWyA1fCGxP3xcEW6kB3Gf8imPRW-FJ9iXcTx2lw",
                        "e": "AQAB",
                        "p": "9S2O01p6o3p8JS-8XtdeRgwAxTqTu8D5O0VjNAVH0ZYyyaLHTkw-kPEMt0dTtOK_oPBe-ZvvLsrtVuASwDGW0DDDO73RnOnlM4XkydvrTukEOV9KQDeBJo3ybhgVuhvKrpsN-lBroXcA0YrqhfZMmxh_ThoUrC7CL9OJYB9-pec",
                        "q": "v9_NaYZgtPMat1bvjLWMUT_j4Q2at_5aVwMnyzzgy2_46rjbEEEcmYi1uCzQvFjA1cva9jonJlP6cQIeun_ZMak97j8G2DB2iXptR0Aetwg241lIwYHIGgHczGD9CTe4O9I7N_iMiD2xlrQzGOr7D3JZkM5-6BYymvjoMzSmM9E",
                        "dp": "lRuE3jMLnLqUH8V9SSyvz-fi3A_44tnEeXCEmZGQkP1Im-pcTdj-wAVpV1mQpdS0-DrXd_SGrS2K1CfoH2zJLIpLYdzaSxTQaNpIPx95Zv89q2qxbIaVDA6N3rjVFd9rD2-LO62HF6aZH9bdNGWLR1PJsIUaB3FUdeOvi3779gc",
                        "dq": "cgLsLc35XMwvjc2MnhGqhQTvxWSuELKEv7tSRAOyl2-7es3I7YmjEuAXCo8moSQjwWZWf4TiinXQFKJr2-noBwhHkm_FA2UYqmwizvmcxqmM497DyqfxXPLKXm8rK_T99h3frkx0ROhTw_bjfeTytaT-73qkEghOnaNVZkfckmE",
                        "qi": "XNc88m36_EJGsV1b41DuV9Y3gy_PH2MzpmMh-SUmMEodnjy_JXl25LfgXnq4SxTkBZG_RH-NWAXqPhRRr4V77XnQhW2jhns_XkZzTB1VtKZOmiHw1xEZZShbN7Th0eOKFMQdEuduYmgTLwY90xmzy2KnhS3P9HpJvTRA7izcsuo"
                     }
                  ]
            }
         },
         "resource": {
            "resourceUrl": "https://matls-auth.mockinsurance.poc.raidiam.io/open-insurance/insurance-patrimonial/v1",
            "consentUrl": "https://matls-api.mockinsurance.opinbrasil.com.br/open-insurance/consents/v2/consents",
            "brazilCpf": "76109277673",
            "brazilOrganizationId": "4b75db2e-a0c0-4359-a077-684e88fa695c"
         },
         "consent": {
            "productType": "personal"
         },
         "directory": {
            "client_id": "7bb6d34e-64e5-47f0-a755-a2d857eeff7d",
            "discoveryUrl": "https://auth.sandbox.directory.opinbrasil.com.br/.well-known/openid-configuration",
            "apibase": "https://matls-api.sandbox.directory.opinbrasil.com.br/"
         },
         "server": {
            "discoveryUrl": "https://auth.mockinsurance.opinbrasil.com.br/.well-known/openid-configuration"
         },
         "mtls": {
            "cert": "-----BEGIN CERTIFICATE-----\nMIIHOjCCBiKgAwIBAgIUW5yw3BGWTT45DA5Dj+vDDoSq0XMwDQYJKoZIhvcNAQEL\nBQAwdzELMAkGA1UEBhMCQlIxHjAcBgNVBAoTFU9wZW4gSW5zdXJhbmNlIEJyYXNp\nbDEXMBUGA1UECxMOT3BlbiBJbnN1cmFuY2UxLzAtBgNVBAMTJk9wZW4gSW5zdXJh\nbmNlIFNBTkRCT1ggSXNzdWluZyBDQSAtIEcxMB4XDTI1MDMxMDE3MDkwMFoXDTI2\nMDQwOTE3MDkwMFowggFKMQswCQYDVQQGEwJCUjELMAkGA1UECBMCU1AxEjAQBgNV\nBAcTCVNBTyBQQVVMTzEmMCQGA1UEChMdT1BFTiBJTlNVUkFOQ0UgQlJBU0lMIC0g\nUEVFUlMxOjA4BgNVBAMTMWh0dHBzOi8vbWF0bHMtYXBpLm1vY2tpbnN1cmFuY2Uu\nb3BpbmJyYXNpbC5jb20uYnIxFzAVBgNVBAUTDjE0NzIzMzc5MDAwMTcyMR0wGwYD\nVQQPExRQcml2YXRlIE9yZ2FuaXphdGlvbjETMBEGCysGAQQBgjc8AgEDEwJCUjEz\nMDEGA1UEYRMqT1BJQlItNGI3NWRiMmUtYTBjMC00MzU5LWEwNzctNjg0ZTg4ZmE2\nOTVjMTQwMgYKCZImiZPyLGQBARMkN2JiNmQzNGUtNjRlNS00N2YwLWE3NTUtYTJk\nODU3ZWVmZjdkMIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAp03w/oE6\nrYzGHNAFxFM0aQsM3kDe/WeecBWDHrQDvXdPel00vyQ9gO4g0OcdBlzHoCWOqn/L\n3/S0TJC9WBts1/Ekd1SS1V3q5ip06f1llwqNCnU2q48ucPeGESHij8li9MFFnhCM\nQuIA1zGqZ5g6DozNAPEyNeO2yPBMaOODk8yA1vWiDj1cgLPHEZN841eSfXBcE/FK\n1rUdxGzLnf4/T334bLiSyzFr7URFwOqgiGE+SOMPALrxtEztAvFqs1Bju2UmoVbQ\nYD+od1tgx4S+9csOxkJ2f/9iQHqOi9b5bg5hjB1wDf4AJHw2Lltsq0gM1Yd5OVsq\nGNdton/2n2zRFQIDAQABo4IC5zCCAuMwDAYDVR0TAQH/BAIwADAdBgNVHQ4EFgQU\nudCEF7Hr9ePZRgdzeILbCtr/PZ0wHwYDVR0jBBgwFoAUHupycfG7JdfqbbUdIWNy\nTRMVpH4wRQYIKwYBBQUHAQEEOTA3MDUGCCsGAQUFBzABhilodHRwOi8vb2NzcC5z\nYW5kYm94LnBraS5vcGluYnJhc2lsLmNvbS5icjBEBgNVHR8EPTA7MDmgN6A1hjNo\ndHRwOi8vY3JsLnNhbmRib3gucGtpLm9waW5icmFzaWwuY29tLmJyL2lzc3Vlci5j\ncmwwPAYDVR0RBDUwM4IxaHR0cHM6Ly9tYXRscy1hcGkubW9ja2luc3VyYW5jZS5v\ncGluYnJhc2lsLmNvbS5icjAOBgNVHQ8BAf8EBAMCBaAwEwYDVR0lBAwwCgYIKwYB\nBQUHAwIwggGhBgNVHSAEggGYMIIBlDCCAZAGCisGAQQBg7ovZAEwggGAMIIBNgYI\nKwYBBQUHAgIwggEoDIIBJFRoaXMgQ2VydGlmaWNhdGUgaXMgc29sZWx5IGZvciB1\nc2Ugd2l0aCBSYWlkaWFtIFNlcnZpY2VzIExpbWl0ZWQgYW5kIG90aGVyIHBhcnRp\nY2lwYXRpbmcgb3JnYW5pc2F0aW9ucyB1c2luZyBSYWlkaWFtIFNlcnZpY2VzIExp\nbWl0ZWRzIFRydXN0IEZyYW1ld29yayBTZXJ2aWNlcy4gSXRzIHJlY2VpcHQsIHBv\nc3Nlc3Npb24gb3IgdXNlIGNvbnN0aXR1dGVzIGFjY2VwdGFuY2Ugb2YgdGhlIFJh\naWRpYW0gU2VydmljZXMgTHRkIENlcnRpY2ljYXRlIFBvbGljeSBhbmQgcmVsYXRl\nZCBkb2N1bWVudHMgdGhlcmVpbi4wRAYIKwYBBQUHAgEWOGh0dHA6Ly9yZXBvc2l0\nb3J5LnNhbmRib3gucGtpLm9waW5icmFzaWwuY29tLmJyL3BvbGljaWVzMA0GCSqG\nSIb3DQEBCwUAA4IBAQBPQRZDkNeneEyR053rLWmQDH6/roLfZ6+iGR9MdytKBicR\nuZI9E1S/pToOd5I65AxYZD1/e6uipZG20u5CiiQl8hJmp3zkCIuLZIZl653IN5FY\nkjyng+/ReRfjAzwoWFgCTzhQ/mka49f+IhX/AP5JrAQyygOffrgNrdnO3slaLdnT\nMR62hJ8j/S8MOMni+T48bNrYQD+Beh1dLni+mJX+2PcwEhB6c6lap2NQ6fGyyKvz\nvGv9W1u7q4CPIOakMit3P8TAyp/+fiRsMpgi8oQQOB1IzY0lQstHtMcbZYJtNE7D\njFc8+IppmJwq2nECjy29BsQkfkuQBdXBe8LHYF78\n-----END CERTIFICATE-----",
            "key": "-----BEGIN PRIVATE KEY-----\nMIIEvgIBADANBgkqhkiG9w0BAQEFAASCBKgwggSkAgEAAoIBAQCnTfD+gTqtjMYc\n0AXEUzRpCwzeQN79Z55wFYMetAO9d096XTS/JD2A7iDQ5x0GXMegJY6qf8vf9LRM\nkL1YG2zX8SR3VJLVXermKnTp/WWXCo0KdTarjy5w94YRIeKPyWL0wUWeEIxC4gDX\nMapnmDoOjM0A8TI147bI8Exo44OTzIDW9aIOPVyAs8cRk3zjV5J9cFwT8UrWtR3E\nbMud/j9PffhsuJLLMWvtREXA6qCIYT5I4w8AuvG0TO0C8WqzUGO7ZSahVtBgP6h3\nW2DHhL71yw7GQnZ//2JAeo6L1vluDmGMHXAN/gAkfDYuW2yrSAzVh3k5WyoY122i\nf/afbNEVAgMBAAECggEAQkgSrgGsqY0X/9o6Lql4HhWOp46zyVj/4A/lvog64xkd\nl7DNcNx+sVGmFp05VofzXnMCrnGq57Meqya8nOdgm7yhYdVTxsxKf51abElDsi8v\n6XC+lAFJuN+Xcbom9Cgo2Cap2hFcQDMheh/nDtu0RIdrwG/OIKNyivEIlJVuT2MU\n7afvfU4FAczYO896soBoNzkgfT7YY++Ww8MbOcyO5WiBRivoWfHrsLu8h6zjdBn3\nRMTMaTX6/nUXCJDIq8f11c9mgQuxQMPXD/pEVXcqz+FE3mABfM7UIJt3c3VMlH4Y\npW02AJ2GQ1WIIt5iJ9aouzmjjRrzcXnv1PsCMJIUEQKBgQDkjskXa66mWd9ZaTlb\n8xRzaqBDslISlh5K2I1VKKvRyZ2kHCE9dc/+lBE/uU4teEe5lN7T5VvcktP2WKfc\nRiGWKrzUqQN6+hp16ANBYid5R0D59Vdu8X3XLt7DbjPIWb+GP4Y/Lmus8Emoz6NI\nECsJ9HhEiHYYOwd6jkXuGW8sVwKBgQC7ZGdpuv6yNaQEMNCKOMKkGwrczgHrg/2x\nuE6w+ifJg+kE25pOS4mtr+RyuuNKeFztHH2IyEnw69WXcUyo7JC28u2IbmKI0sAJ\nn7LKVAQY7XvMA8k7QOLy6vZOTR1p2qkzXyXtVdq/GeS+ba5uS8DqQB++MEJCX1tG\ngO7AgvOKcwKBgQCfBlYWTJ8tMXT8wgDd4EjHcVXnJEiElBypmPjlWrIJ+o0LpWLf\nX3yDtkQ2IVmqu3i0QEe2CWycETEXw2GwGr+9uyi9kodQZnpItVCmioPKl3A3OqRG\nFhKnyP3H3oJ7ES74WnSuuz7CCkJGCYqjVlSLzaRsksIQY+n1NM6lNt8qawKBgCpt\n/nhTLc4+FQgZ4W4akf/EW75JKugft7agy7iIu6+GHaHK83Jc6iyYkfpkVIiNHkVV\n2Rq6dvuE+pTSw4/QGKhD8wKcM9VVGsRTE5F6Wn8mboxwIwU2mOx1xRVPoqRQLVWD\narwFX4U7oK55eTBiGKkxob5XgPk0TB93nBeczvX/AoGBAIGGg37vsWForhnawQ0x\nLhvzTMNkeh1RNSOzm6B8yKAOF+NpCeRZpG3jidSlHoFDuEVv7gfjtWEYcFQ7x2ly\np+kaOT3pUietBGudjsbu3vOwR7SVrCPH/Nh6nstGVucLCOb8KefOlHNtU6TIWNaZ\nrP3FmoTYFaSvR2wCozZ5OSWe\n-----END PRIVATE KEY-----\n"
         }
      }
      ```
      </details>
   5. Clique em _"JSON"_ e cole a configuração fornecida no campo
   6. Clique em _"Create Test Plan"_
   7. Clique em _"Run Test"_ para rodar o módulo de teste desejado
   8. Use as credenciais do usuário desejado, disponíveis no início desta página, na etapa de redirecionamento

4. **Para uso via Postman,** disponibilizamos uma collection inicial pronta e o seguinte passo a passo:
   1. Baixe a collection JSON disponível aqui: [OPIN Quotes.postman_collection.json](https://github.com/user-attachments/files/21582817/OPIN.Quotes.postman_collection.json)
   2. Abra o Postman
   3. Importe o arquivo baixado
   3. Execute as requisições da collection para testar os endpoints simulados, verificando respostas e comportamentos. A collection contém:
      - Uma requisição para geração de token
      - Uma requisição para criação de cotação no Mock OPIN

⚠️ Importante: Para que a collection funcione corretamente, especialmente nas operações que envolvem criptografia (como envio de payloads protegidos), é necessário instalar a seguinte biblioteca utilitária no Postman: https://joolfe.github.io/postman-util-lib/ (instruções para instalação no link).

## 2. Utilizando a Versão Local

Essa versão trata-se do Mock OPIN clonado de repositório open source, com possibilidade de execução local e adaptação conforme as necessidades do participante.

Para usuários que desejam rodar o Mock OPIN localmente, basta seguir as etapas do arquivo README disponível neste repositório: [Mock OPIN GitHub Repository](https://github.com/br-openinsurance/MockOPIN)

Depois de executar os comandos especificados, todos os contêineres necessários estarão em funcionamento, incluindo o servidor Mock OPIN e, opcionalmente, o Conformance Suite, se você o habilitar usando as instruções fornecidas lá.

Há dois modos de uso local:
- **Mock OPIN + CS (localmente):** Executar testes diretamente entre o Mock e o CS localmente.
- **Somente Mock OPIN (localmente):** Interaja com os endpoints do Mock OPIN manualmente usando ferramentas como o Postman ou a partir de sua própria implementação.

Para obter referência sobre os endpoints disponíveis, consulte a seção [APIs disponíveis](https://github.com/br-openinsurance/MockOPIN/wiki/APIs-Available).