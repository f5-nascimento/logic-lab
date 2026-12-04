# Bateria de Exercícios – Transcrição de Pseudocódigo



## Desafio 01 – Consulta de Passagem de Ônibus

```text
algoritmo "Primeiro Programa"

var
 
origem, destino: caractere
dataIda, dataVolta: caractere
quantidadePassageiros, tipoViagem: inteiro
valorPassagem, valorTotal: real

inicio

 valorPassagem <- 120.00

    Escreval("====================================")
    Escreval(" SISTEMA DE CONSULTA DE PASSAGENS")
    Escreval("====================================")

    Escreva("Informe a cidade de origem:")
    Leia(origem)

    Escreva("Informe a cidade de destino:")
    Leia(destino)

    Escreva("Informe a data de ida:")
    Leia(dataIda)

    Escreva("Deseja comprar passagem de ida e volta?")
    Escreva("1 - Somente ida")
    Escreva("2 - Ida e volta")
    Leia(tipoViagem)

    Se tipoViagem = 2 entao
        Escreva("Informe a data de volta:")
        Leia(dataVolta)
    FimSe

    Escreva("Informe a quantidade de passageiros:")
    Leia(quantidadePassageiros)

    valorTotal <- valorPassagem * quantidadePassageiros

    Se tipoViagem = 2 entao
        valorTotal <- valorTotal * 2
    FimSe

    Escreva("")
    Escreva("========== RESUMO DA CONSULTA ==========")
    Escreva("Origem: ", origem)
    Escreva("Destino: ", destino)
    Escreva("Data de ida: ", dataIda)

    Se tipoViagem = 2 entao
        Escreva("Data de volta: ", dataVolta)
        Escreva("Tipo de viagem: Ida e volta")
    Senao
        Escreva("Tipo de viagem: Somente ida")
    FimSe

    Escreva("Quantidade de passageiros: ", quantidadePassageiros)
    Escreva("Valor por trecho: R$ ", valorPassagem)
    Escreva("Valor total: R$ ", valorTotal)

    Escreva("=======================================")


fimalgoritmo
```

---

## Desafio 02 – Cálculo de Frete

```text
algoritmo "Primeiro Programa"

var
 
valorCompra, distanciaEntrega, valorFrete: real


inicio

  Escreva("====================================")
    Escreva(" SISTEMA DE CALCULO DE FRETE")
    Escreva("====================================")

    Escreva("Informe o valor total da compra:")
    Leia(valorCompra)

    Escreva("Informe a distancia da entrega em km:")
    Leia(distanciaEntrega)

    Se valorCompra >= 150.00 E distanciaEntrega <= 10 entao
        valorFrete <- 0.00
        Escreva("Frete gratis!")

    Senao Se valorCompra >= 100.00 OU distanciaEntrega <= 5 entao
        valorFrete <- 10.00
        Escreva("Frete reduzido!")

    Senao
        valorFrete <- 20.00
        Escreva("Frete normal!")

    FimSe
    Fimse

    Escreva("")
    Escreva("========== RESUMO DO PEDIDO ==========")
    Escreva("Valor da compra: R$ ", valorCompra)
    Escreva("Distancia da entrega: ", distanciaEntrega, " km")
    Escreva("Valor do frete: R$ ", valorFrete)
    Escreva("Total do pedido: R$ ", valorCompra + valorFrete)
    Escreva("======================================")

fimalgoritmo

```

## Desafio 03 – Atendimento Telefonico

```text
algoritmo "Atendimento Telefonico"

var
    opcao: inteiro

inicio

    Escreva("====================================")
    Escreva(" BEM-VINDO AO ATENDIMENTO DIGITAL")
    Escreva("====================================")

    Escreva("Para continuar, escolha uma das opcoes:")
    Escreva("")
    Escreva("1 - Consultar planos de internet")
    Escreva("2 - Consultar faturas e pagamentos")
    Escreva("3 - Solicitar suporte tecnico")
    Escreva("4 - Conhecer ofertas e promocoes")
    Escreva("5 - Falar com um atendente")
    Escreva("")
    Escreva("Digite a opcao desejada:")
    Leia(opcao)

    Escreva("")

    Escolha opcao

        Caso 1
            Escreva("Voce selecionou: Planos de internet")
            Escreva("Confira nossos planos disponiveis.")

        Caso 2
            Escreva("Voce selecionou: Faturas e pagamentos")
            Escreva("Consulte suas faturas e situacao financeira.")

        Caso 3
            Escreva("Voce selecionou: Suporte tecnico")
            Escreva("Seu atendimento tecnico sera iniciado.")

        Caso 4
            Escreva("Voce selecionou: Ofertas e promocoes")
            Escreva("Confira nossas ofertas especiais.")

        Caso 5
            Escreva("Voce selecionou: Falar com atendente")
            Escreva("Aguarde enquanto transferimos sua ligacao.")

        OutroCaso
            Escreva("Opcao invalida!")
            Escreva("Por favor, reinicie o atendimento.")

    FimEscolha

    Escreva("")
    Escreva("Obrigado por entrar em contato!")

fimalgoritmo
```

## Desafio 04 – Caixa Eletrônico

```text
algoritmo "Simulador de Caixa Eletronico"

var
    opcao: inteiro
    saldo, valorOperacao: real
    limiteCredito, limiteDisponivel: real

inicio

    saldo <- 1000.00
    limiteCredito <- 500.00
    limiteDisponivel <- limiteCredito

    Escreva("====================================")
    Escreva("       CAIXA ELETRONICO")
    Escreva("====================================")

    Escreva("Bem-vindo ao nosso banco!")

    Escreva("")
    Escreva("Escolha a operacao desejada:")
    Escreva("1 - Consultar saldo")
    Escreva("2 - Realizar saque")
    Escreva("3 - Realizar deposito")
    Escreva("4 - Consultar limite disponivel")
    Escreva("5 - Encerrar atendimento")

    Leia(opcao)

    Escolha opcao

        Caso 1
            Escreva("Seu saldo atual e: R$ ", saldo)

        Caso 2
            Escreva("Informe o valor que deseja sacar:")
            Leia(valorOperacao)

            Se valorOperacao > 0 E valorOperacao <= saldo entao
                saldo <- saldo - valorOperacao
                Escreva("Saque realizado com sucesso!")
                Escreva("Novo saldo: R$ ", saldo)
            Senao
                Escreva("Nao foi possivel realizar o saque.")
                Escreva("Verifique o valor informado e seu saldo.")
            FimSe

        Caso 3
            Escreva("Informe o valor que deseja depositar:")
            Leia(valorOperacao)

            Se valorOperacao > 0 entao
                saldo <- saldo + valorOperacao
                Escreva("Deposito realizado com sucesso!")
                Escreva("Novo saldo: R$ ", saldo)
            Senao
                Escreva("Valor de deposito invalido!")
            FimSe

        Caso 4
            Escreva("Informe o valor utilizado do limite de credito:")
            Leia(valorOperacao)

            Se valorOperacao >= 0 E valorOperacao <= limiteCredito entao
                limiteDisponivel <- limiteCredito - valorOperacao
                Escreva("Limite total: R$ ", limiteCredito)
                Escreva("Limite utilizado: R$ ", valorOperacao)
                Escreva("Limite disponivel: R$ ", limiteDisponivel)
            Senao
                Escreva("Valor informado invalido!")
            FimSe

        Caso 5
            Escreva("Atendimento encerrado.")
            Escreva("Obrigado por utilizar nosso banco!")

        OutroCaso
            Escreva("Opcao invalida!")
            Escreva("Selecione uma das opcoes disponiveis.")

    FimEscolha

    Escreva("====================================")

fimalgoritmo
```

## Desafio 05 – Quadrado Perfeito

```text
algoritmo "Quadrado Perfeito"

var
    i, quadrado: inteiro

inicio

    i <- 1

    Escreva("====================================")
    Escreva("   10 PRIMEIROS QUADRADOS PERFEITOS")
    Escreva("====================================")

    Enquanto i <= 10 faca

        quadrado <- i * i

        Escreva(i, " x ", i, " = ", quadrado)

        i <- i + 1

    FimEnquanto

    Escreva("====================================")
    Escreva("Processamento finalizado!")

fimalgoritmo
```


## Desafio 06 – Sistema de Autoabastecimento

```text
algoritmo "Sistema de Autoabastecimento"

var
    tipoCombustivel, continuar: caractere
    litros, precoLitro, valorAbastecimento, totalArrecadado: real

inicio

    totalArrecadado <- 0
    continuar <- "S"

    Escreva("====================================")
    Escreva("     SISTEMA DE ABASTECIMENTO")
    Escreva("====================================")

    Enquanto continuar = "S" faca

        Escreva("")
        Escreva("Escolha o tipo de combustivel:")
        Escreva("G - Gasolina")
        Escreva("E - Etanol")
        Escreva("D - Diesel")
        Leia(tipoCombustivel)

        Escreva("Informe a quantidade de litros:")
        Leia(litros)

        Se tipoCombustivel = "G" entao
            precoLitro <- 6.00
        Senao Se tipoCombustivel = "E" entao
            precoLitro <- 4.00
        Senao Se tipoCombustivel = "D" entao
            precoLitro <- 5.50
        Senao
            precoLitro <- 0
            Escreva("Tipo de combustivel invalido!")
        FimSe
        Fimse
        Fimse

        Se precoLitro > 0 E litros > 0 entao
            valorAbastecimento <- litros * precoLitro
            totalArrecadado <- totalArrecadado + valorAbastecimento

            Escreva("Valor do abastecimento: R$ ", valorAbastecimento)
        FimSe

        Escreva("")
        Escreva("Deseja registrar outro abastecimento?")
        Escreva("S - Sim")
        Escreva("N - Nao")
        Leia(continuar)

    FimEnquanto

    Escreva("")
    Escreva("========== FECHAMENTO ==========")
    Escreva("Total arrecadado: R$ ", totalArrecadado)
    Escreva("================================")

fimalgoritmo
```

## Desafio 07 – Instagram

```text
algoritmo "Instagram"

var
    identificador, senha: caractere

inicio

    Escreva("====================================")
    Escreva("          ENTRAR NO INSTAGRAM")
    Escreva("====================================")

    Repita

        Escreva("")
        Escreva("Numero de celular, nome de usuario ou email:")
        Leia(identificador)

        Escreva("Senha:")
        Leia(senha)

        Se identificador <> "f5" OU senha <> "mikasa" entao
            Escreva("")
            Escreva("As informações de login que você inseriu estão incorretas. ")
        FimSe

    Ate identificador = "f5" E senha = "mikasa"

    Escreva("")
    Escreva("Bem-vindo ao Instagram!")
    Escreva("====================================")

fimalgoritmo
```

## Desafio 08 – Totem de Autoatendimento

```text
algoritmo "Totem de Autoatendimento"

var
    opcao, quantidade: inteiro
    continuar: caractere
    preco, subtotal, totalPedido: real

inicio

    totalPedido <- 0
    continuar <- "S"

    Escreva("====================================")
    Escreva("       AUTOATENDIMENTO")
    Escreva("====================================")

    Repita

        Escreva("")
        Escreva("========== CARDAPIO ==========")
        Escreva("1 - Hamburguer       R$ 18,00")
        Escreva("2 - X-Bacon          R$ 24,00")
        Escreva("3 - Batata frita     R$ 12,00")
        Escreva("4 - Refrigerante     R$ 7,00")
        Escreva("5 - Suco             R$ 8,00")
        Escreva("6 - Finalizar pedido")
        Escreva("==============================")

        Escreva("Escolha uma opcao:")
        Leia(opcao)

        Escolha opcao

            Caso 1
                preco <- 18.00
                Escreva("Produto selecionado: Hamburguer")

            Caso 2
                preco <- 24.00
                Escreva("Produto selecionado: X-Bacon")

            Caso 3
                preco <- 12.00
                Escreva("Produto selecionado: Batata frita")

            Caso 4
                preco <- 7.00
                Escreva("Produto selecionado: Refrigerante")

            Caso 5
                preco <- 8.00
                Escreva("Produto selecionado: Suco")

            Caso 6
                preco <- 0
                continuar <- "N"
                Escreva("Finalizando pedido...")

            OutroCaso
                preco <- 0
                Escreva("Opcao invalida!")

        FimEscolha

        Se opcao >= 1 E opcao <= 5 entao

            Escreva("Informe a quantidade desejada:")
            Leia(quantidade)

            subtotal <- preco * quantidade
            totalPedido <- totalPedido + subtotal

            Escreva("Subtotal do item: R$ ", subtotal)

            Escreva("")
            Escreva("Deseja adicionar outro produto?")
            Escreva("S - Sim")
            Escreva("N - Nao")
            Leia(continuar)

        FimSe

    Ate continuar = "N"

    Escreva("")
    Escreva("====================================")
    Escreva("          RESUMO DO PEDIDO")
    Escreva("====================================")
    Escreva("Valor total do pedido: R$ ", totalPedido)
    Escreva("Obrigado pela preferencia!")
    Escreva("====================================")

fimalgoritmo
```

## Desafio 09 – Six Seven - Farmando Aura

```text
algoritmo "Six Seven - Farmando Aura"

var
    i: inteiro

inicio

    Escreva("====================================")
    Escreva("       SIX SEVEN - FARMANDO AURA")
    Escreva("====================================")

    Para i de 1 ate 100 faca

        Se i = 67 entao
            Escreval("67! FARMANDO AURA!")
        Senao
            Escreval(i)
        FimSe

    FimPara

    Escreva("====================================")
    Escreva("Desafio concluido! Aura maxima!")
    Escreva("====================================")

fimalgoritmo
```


## Desafio 10 – Tabela Price

```text
algoritmo "Simulador Tabela Price"

var
    valorFinanciado, taxaJuros, parcela: real
    juros, amortizacao, saldoDevedor: real
    totalPago, totalJuros: real
    quantidadeParcelas, i: inteiro

inicio

    Escreva("====================================")
    Escreva("    SIMULADOR DE FINANCIAMENTO")
    Escreva("====================================")

    Escreva("Informe o valor financiado:")
    Leia(valorFinanciado)

    Escreva("Informe a taxa de juros mensal (%):")
    Leia(taxaJuros)

    Escreva("Informe a quantidade de parcelas:")
    Leia(quantidadeParcelas)

    taxaJuros <- taxaJuros / 100

    parcela <- valorFinanciado *
               (taxaJuros * (1 + taxaJuros) ^ quantidadeParcelas) /
               ((1 + taxaJuros) ^ quantidadeParcelas - 1)

    saldoDevedor <- valorFinanciado
    totalPago <- 0
    totalJuros <- 0

    Escreva("")
    Escreva("========== TABELA DE FINANCIAMENTO ==========")
    Escreva("Parcela | Prestacao | Juros | Amortizacao | Saldo")

    Para i de 1 ate quantidadeParcelas faca

        juros <- saldoDevedor * taxaJuros

        amortizacao <- parcela - juros

        saldoDevedor <- saldoDevedor - amortizacao

        totalPago <- totalPago + parcela
        totalJuros <- totalJuros + juros

        Escreva(i, " | R$ ", parcela, " | R$ ", juros,
                " | R$ ", amortizacao, " | R$ ", saldoDevedor)

    FimPara

    Escreva("")
    Escreva("========== RESUMO DO FINANCIAMENTO ==========")
    Escreva("Valor financiado: R$ ", valorFinanciado)
    Escreva("Valor da parcela: R$ ", parcela)
    Escreva("Total pago: R$ ", totalPago)
    Escreva("Total de juros: R$ ", totalJuros)
    Escreva("=============================================")

fimalgoritmo
```

---

