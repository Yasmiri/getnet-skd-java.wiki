 //--------Requisição contendo os dados para pagamento com boleto

        Credenciar cred = new Credenciar();

     //----------------Requisição contendo os dados para pagamento com cartão de crédito--

      int Amount = 125000;

     //--------Requisição contendo os dados para pagamento com boleto
    
  //--------Requisição boleto order---------------------------------

    String order_id = "1234";

  //--------Requisição boleto order---------------------------------

    
  //--------Requisição boleto --------------------------------------

    String our_number = "2";

    String document_number_boleto = "103111";

   String instruction = "Não receber após o vencimento";

   String provider = "santander";

//--------Requisição boleto -------------------------------------

    
  //--------Requisição boleto customer ----------------------------

     String first_name = "João";

     String name = "João da Silva";

     DocumentEnum documentEnun = DocumentEnum.CPF;

     String document_number = "12345678912";

   //--------Requisição boleto customer ---------------------------

    
   //--------Requisição boleto billing ---------------------------

    String street = "Av. Brasil";

    String number = "1000";

    String complement = "Sala 1";

    String district = "São Geraldo";

    String city = "Porto Alegre";

    String state = "RS";

    String postal_code = "06719040";

    
     //--------Formatacao data ------------------------------------

    SimpleDateFormat sd = new SimpleDateFormat("dd/MM/yyyy"); 

    Calendar hoje = Calendar.getInstance();

    hoje.add(Calendar.DAY_OF_MONTH, +2);

    Date date = hoje.getTime(); 

   //--------Formatacao data ---------------------------------------

         PagamentoBoletoHTTP pagamentoBoleto = new PagamentoBoletoHTTP();
         String payment_id = pagamentoBoleto.PagamentoBoleto(Credenciar.ambiente, Credenciar.ClientID, Credenciar.ClientSecret,  Credenciar.setSeller_id, Amount, order_id, our_number, document_number_boleto, sd.format(date), instruction, first_name, name, documentEnun, document_number,provider, street, number, complement, district, city, state, postal_code);
         // link do boleto
        // https://api-homologacao.getnet.com.br/v1/payments/boleto/{payment_id}/html
    }