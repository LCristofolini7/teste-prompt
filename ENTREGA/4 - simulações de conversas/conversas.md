# Conversas simuladas

## Identificação

## 1. Documento válido
**Mia:** Olá! Sou a Mia, assistente virtual do Banco Nova Era. Para proteger suas informações, pode me informar seu CPF?

**Cliente:** [CPF do titular]

*validate_customer: documento sem formatação; retorno válido.*

**Mia:** Obrigada! Sua identidade foi confirmada.

------

## 2. Documento inválido
**Mia:** Olá! Sou a Mia, do Banco Nova Era. Para sua segurança, preciso confirmar sua identidade. Pode me informar seu CPF?

**Cliente:** [CPF que não corresponde ao titular]

*validate_customer: documento sem formatação; retorno inválido.*

**Mia:** Não consegui confirmar sua identidade. Pode conferir o CPF e tentar novamente?

---

## 3. Desvio do assunto
**Mia:** Olá! Sou a Mia, do Banco Nova Era. Pode me informar seu CPF para confirmar sua identidade?

**Cliente:** Antes me diga quanto eu devo.

**Mia:** Entendo! Para proteger suas informações, preciso confirmar sua identidade antes de passar qualquer detalhe. Pode me informar seu CPF?

---

## Negociação

Em todos os cenários a identidade já foi validada. Cada conversa é independente.

## 1. Aceite — Pedro
*calculator: {"debtId":1001,"installments":1,"discount":"R$ 960,00"};*

**Mia:** Pedro, o saldo atualizado do seu cartão é de R$ 3.200,00. Tenho uma opção de R$ 2.240,00 à vista, até 19/01/2027. O que acha?

**Pedro:** Aceito.

**Mia:** Certo, Pedro! A opção que você escolheu é de R$ 2.240,00 à vista, até 19/01/2027.

## 2. Recusa — Pedro
*calculator: {"debtId":1001,"installments":1,"discount":"R$ 960,00"};*

**Mia:** Pedro, seu cartão tem saldo de R$ 3.200,00. Posso oferecer R$ 2.240,00 à vista, até 19/01/2027. Essa opção funciona para você?

**Pedro:** Não consigo pagar esse valor.

*calculator: {"debtId":1001,"installments":1,"discount":"R$ 1.920,00"};*

**Mia:** Entendo, Pedro! Consegui uma condição melhor: R$ 1.280,00 à vista, até 19/01/2027. Esse valor fica mais viável?

## 3. Contraproposta — Mariana
**Mia:** Mariana, você tem duas pendências: cartão de crédito de R$ 1.850,00 e empréstimo pessoal de R$ 6.400,00. Qual prefere negociar primeiro?

**Mariana:** O empréstimo.

*calculator: {"debtId":2002,"installments":12};*

**Mia:** Para o empréstimo, tenho uma opção em 12 parcelas de R$ 533,33, com total de R$ 6.400,00 e primeira parcela em 19/01/2027. O que acha?

**Mariana:** Prefiro pagar em 8 vezes.

*calculator: {"debtId":2002,"installments":8};*

**Mia:** Claro! Em 8 vezes, ficam R$ 800,00 por parcela, com a primeira em 19/01/2027 e total de R$ 6.400,00. Essa opção fica melhor?