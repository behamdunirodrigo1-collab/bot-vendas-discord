# Programa de afiliados

O lojista convida pessoas para divulgar a loja. Cada uma tem o próprio cupom: quem compra com ele ganha desconto, e o afiliado ganha uma parte da venda.

## Como funciona

1. O lojista escolhe a pessoa, o código do cupom, o desconto do cliente e a comissão.
2. O bot envia o cupom e o link da página de ganhos no privado do afiliado.
3. A cada venda paga com o cupom, o bot soma a comissão e avisa o afiliado.
4. O afiliado pede o saque por Pix quando chega ao valor mínimo da loja.
5. O lojista paga pelo aplicativo do banco e marca o saque como pago.

## A conta

A comissão é calculada sobre o que o cliente pagou, já com o desconto. Em uma compra de R$ 100, com 10% de desconto e 15% de comissão:

| Quem | Valor |
|---|---|
| O cliente paga | R$ 90,00 |
| O afiliado ganha | R$ 13,50 |
| Fica com o lojista | R$ 76,50, menos a taxa do serviço de pagamento |

O lojista escolhe as duas porcentagens, de 1% a 90%. Se ele mudar depois, o que o afiliado já ganhou continua igual.

## O que o lojista vê

Todos os afiliados, as vendas de cada um, quanto falta pagar e os saques pedidos:

![Tela Afiliados com um saque para pagar, três afiliados e o link da página deles](../imagens/afiliados-lista.jpg)

Para pagar, o lojista escaneia um QR Code com a chave e o valor preenchidos. Se houver algum problema, ele recusa com um motivo, e o valor volta para o saldo do afiliado:

![Janela Pagar saque com QR Code, valor, nome e chave Pix](../imagens/afiliados-pagar.jpg)

## O que o afiliado vê

Uma página só dele, aberta com a conta do Discord. Ela mostra o saldo, quantas pessoas usaram o cupom, os saques e cada venda:

![Página do afiliado com o saldo para sacar, o cupom, os saques e as vendas](../imagens/afiliado-area.jpg)

| Pedir o saque | Falar com o dono |
|---|---|
| ![Janela para escolher o tipo de chave Pix e pedir o saque](../imagens/afiliado-saque.jpg) | ![Mensagem pronta para o dono com o valor disponível](../imagens/afiliado-contato.jpg) |

A mensagem chega no privado do dono do servidor com o saldo real, colocado pelo bot. Se o privado estiver fechado, ela vai para o canal de registros da loja.

## Regras e limites

- **O bot não transfere dinheiro.** Quem paga o afiliado é o lojista, e nós não participamos desse pagamento.
- **O afiliado não usa o próprio cupom** nas compras pelo Discord. No Minecraft, isso só vale para quem ligou o nick à conta do Discord.
- **Cada afiliado vê só os próprios ganhos.** A página não mostra quem comprou.
- **A chave Pix fica criptografada** e é apagada quando o saque termina. Sobra uma versão com parte escondida.
- **Venda devolvida:** o lojista pode tirar a comissão que ainda não foi paga.
- **Saque:** é sempre do saldo inteiro. O valor mínimo começa em R$ 10, e o lojista pode mudar.

---

*As telas são do próprio sistema, em uma cópia de teste. As pessoas, as vendas e as chaves Pix são inventadas, e o QR Code não serve para pagar.*

Voltar para a [página inicial](../README.md).
