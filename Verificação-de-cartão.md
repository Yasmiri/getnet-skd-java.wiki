`Credenciar cred = new Credenciar();`

        `String cardNumber = "5155901222280001";`
        `BrandEnum brand = BrandEnum.MASTERCARD;`
        `String cardholder_name = "JOAO DA SILVA";`
        `String expiration_month = "12";`
        `String expiration_year = "20";`
        `String security_code = "123";`
````
       `VerificacaoDeCartaoHTTP  v = new VerificacaoDeCartaoHTTP(Credenciar.ambiente, Credenciar.ClientID, Credenciar.ClientSecret, cardNumber, brand, cardholder_name, expiration_month, expiration_year, security_code);`
