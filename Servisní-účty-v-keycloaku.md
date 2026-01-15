Servisní účet je možno vytvořit v keycloaku následujícím způsobem: 

## Vytvoření účtu

V realmu kramerius vytvořte nový objekt typu **Client**: 


<details>
<summary><strong>Keycloak 18 a starší</strong></summary>

![image](https://github.com/user-attachments/assets/63d5dbe3-8f68-477a-b0b8-d062573cd7e4)


![image](https://github.com/user-attachments/assets/8c50b39f-027e-475b-adfa-9fda9fa237b3)




Poté v nastavení klienta zvolit následující: 


![image](https://github.com/user-attachments/assets/26046896-919e-4add-a7a6-63dd812733e0)

![image](https://github.com/user-attachments/assets/ab5e654b-42a6-4ae3-985a-083865ae8747)

![image](https://github.com/user-attachments/assets/a72e93cd-44ea-4d9e-b002-5b8b6643469a)

a v sekci Advanced settings:

<img width="1065" height="728" alt="image" src="https://github.com/user-attachments/assets/5f45cc39-c3ae-4a2d-a716-7d4001fb69bc" />


Poté objekt uložit.   

</details>

<details>
<summary><strong>Keycloak 22 a mladší</strong></summary>

![image](https://github.com/user-attachments/assets/2b9bd33d-91d9-4511-8ec1-394da5cab64f)


<img width="1356" height="1214" alt="image" src="https://github.com/user-attachments/assets/b3a06a11-38b5-4085-a875-999f22577ada" />

V nastavení zvolte volbu **Client authentication** a **Service roles** 

![image](https://github.com/user-attachments/assets/49b34001-2352-498e-b6c0-b1a321fe050b)

Na další straně vyplnít **Valid redirect URIs**
![image](https://github.com/user-attachments/assets/819d6fdc-2fa3-4f04-a1f4-a31eb90e9ea1)

Pak objekt typu klient uložit.  Měl by se objevit v tabulce všech klientů

<img width="980" height="675" alt="image" src="https://github.com/user-attachments/assets/55364bf3-2640-4c8f-b78d-4a3d0af29422" />

Poté je možno ještě změnit expiraci vydávaného tokenu pro klienta.  Viz následujíc nastavení.  

Clients > krameriusStatisticExport > Advanced > Advanced settings 
<img width="1059" height="200" alt="image" src="https://github.com/user-attachments/assets/8f64c883-fb17-4f82-8837-926b5ba9be02" />

<img width="1065" height="728" alt="image" src="https://github.com/user-attachments/assets/f674705a-837b-4646-9d9e-e3a29d508f27" />



</details>




## Nastavení role pro servisní účet

<details>
<summary><strong>Keycloak 18 a starší</strong></summary>

V objektu client otevřít záložku s rolema pro servisní účet a servisnímu účtu přiřadit odpovídající roli.  Viz následující screenshot: 

![image](https://github.com/user-attachments/assets/5d67670c-c59a-4794-9dc4-263f1326262d)
</details>

<details>
<summary><strong>Keycloak 22 a mladší</strong></summary>
V objektu client otevřít záložku s rolema pro servisní účet a servisnímu účtu přiřadit odpovídající roli. Viz následující screenshotz:

<img width="1208" height="438" alt="image" src="https://github.com/user-attachments/assets/cf2d248f-5ce3-4954-8980-b79763db7d02" />

</details>


## Získání tokenu

Pro komunikaci přes API je důležité zná **clientId** a **secret**.   ClientId jsme vytvářeli spolu s objektem a v našem případě to je `krameriusStatisticExport`, secret lze získat z následovně:

<details>
<summary><strong>Keycloak 18 a starší</strong></summary>

![image](https://github.com/user-attachments/assets/c90df2c9-569b-491c-a12f-73ee6803f921)

</details>


<details>
<summary><strong>Keycloak 22 a mladší</strong></summary>

<img width="1217" height="364" alt="image" src="https://github.com/user-attachments/assets/8bac516f-c758-4b00-98fa-bc29b38414fb" />

<img width="835" height="567" alt="image" src="https://github.com/user-attachments/assets/f7a66744-4f83-4a7f-998e-18e6fe65464c" />

</details>


## Test tokenu

Token je možno vyzkoušet přes OpenAPI následujícím endpointem: 

`https://<k7_instance>/search/openapi/exts/v7.0/index.html#/Z%C3%ADsk%C3%A1n%C3%AD%20servisn%C3%ADho%20tokenu/get_tokens__clientid_`


<img width="919" height="492" alt="image" src="https://github.com/user-attachments/assets/f6061f40-3e94-428f-9433-f37c6d0a43c6" />


a pak ve výsledku je vidět token: 

![image](https://github.com/user-attachments/assets/a183ad4c-be03-482d-92e5-5e8d2069c630)

**Pokud neni k dispozici openapi, lze otestovat nasledovne**

Zadame do terminalu tento prikaz, zmenime <k7_instance> a <secret_dane_instance>:

`curl -X 'GET' 'https://<k7_instance>/search/api/exts/v7.0/tokens/krameriusStatisticExport?secrets=<secret_dane_instance>' -H 'accept: application/json'`

Tento prikaz by mel vratit access_token v json odpovedi, viz priklad nize:

<img width="547" height="85" alt="image" src="https://github.com/user-attachments/assets/866a9f01-c9c9-4c57-ae77-980554ecaf3e" />

Nasledne muzeme otestovat timto prikazem, zmenime <access_token_ktery_vratil_json>:

`curl -H "Authorization: Bearer <access_token_ktery_vratil_json>" https://<k7_instance>/search/api/client/v7.0/user`









 



