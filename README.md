<p align="center"><img src="imagens/icone.png" width="150" alt="Ícone do bot: uma barraca de loja com olhos e ponta de balão de conversa"></p>

# Bot de Vendas KTY

Bot de vendas para Discord com Pix, entrega automática e painel no navegador.

Esta página foi escrita pelo vendedor para o suporte da GGMAX e para quem está pensando em comprar. Ela explica como o bot funciona, quais dados ele usa e o que dá para conferir sem depender da nossa palavra.

| Quer saber | Leia |
|---|---|
| Quais dados o bot pega e com quem divide | [docs/dados.md](docs/dados.md) |
| Se dá para confiar, e quais são os limites | [docs/seguranca.md](docs/seguranca.md) |
| Como conferir uma reclamação | [Para o suporte](#para-o-suporte) |

Site: <https://botdevendas.duckdns.org>

## O que o comprador recebe

Uma **key** no formato `GGMAX-XXXXX-XXXXX`. Ela libera uma loja em um servidor do Discord, sem mensalidade.

1. O comprador entra no site com a conta do Discord.
2. Digita a key.
3. Escolhe um servidor em que ele é dono ou administrador e adiciona o bot.
4. Conecta a própria conta do Mercado Pago ou do PagBank e cria os produtos.

O bot fica hospedado com a gente. O comprador não instala nada, a não ser o plugin de Minecraft, que é opcional.

![Página inicial do site](imagens/inicio.png)

## Como funciona uma venda

```mermaid
sequenceDiagram
    participant C as Cliente
    participant B as Bot
    participant P as Mercado Pago do lojista
    C->>B: Clica em Comprar no Discord
    B->>P: Cria a cobrança na conta do lojista
    P-->>B: Código Pix
    B-->>C: QR Code em um canal privado
    C->>P: Paga pelo aplicativo do banco
    P-->>B: Avisa que houve mudança
    B->>P: Confere situação, valor e número do pedido
    B-->>C: Entrega o produto
```

O dinheiro vai do cliente direto para a conta do lojista. Ele não passa por nós, e não cobramos comissão. O serviço de pagamento pode cobrar a taxa dele.

O aviso do Mercado Pago não libera a entrega sozinho. O bot pergunta de volta ao Mercado Pago e só entrega se o pagamento estiver aprovado, com o valor certo e o número do pedido certo.

## O que dá para vender

- Keys, contas, textos, links e arquivos
- Cargos do Discord, permanentes ou por prazo
- Itens e VIP em servidor de Minecraft Paper, da versão 1.8.8 à 26.4.1
- Kits com vários produtos
- Serviços, em que o bot cobra e a equipe da loja entrega

O painel também tem estoque, cupons, afiliados, avaliações, suporte ligado ao pedido, convites e backup diário.

![Painel da loja com dados de exemplo](imagens/painel.png)

*As imagens usam nomes, valores e vendas inventados.*

## Para o suporte

O que o dono do bot consegue consultar no painel quando há uma reclamação:

| Dúvida | O que dá para ver |
|---|---|
| A key foi usada? | Se foi ativada, quando, por qual conta do Discord e em qual servidor |
| A key está valendo? | Se está liberada ou bloqueada |
| A key era de qual venda? | A anotação feita na criação, por exemplo o número do pedido na GGMAX |

A key funciona uma vez só. Depois de ativada, fica presa à conta que a usou. O dono do bot pode liberar a mudança para outro servidor.

**Dois tipos de reclamação que costumam se misturar:**

- **Quem comprou o bot na GGMAX** fala com o vendedor pelo chat da GGMAX.
- **Quem comprou algo em uma loja que usa o bot** fala com o dono daquela loja. O pagamento foi para a conta dele, e só ele pode devolver.

## O que não está incluído

- O código-fonte do bot não vai junto e não está neste repositório.
- A assinatura "Feito por KTY" é fixa.
- Afiliados são pagos pelo lojista. O bot faz a conta e mostra o QR Code, mas não transfere dinheiro.
- O bot não faz reembolso. O lojista devolve pela conta dele.

## Regras de uso

É proibido usar o bot para vender conteúdo ilegal, contas roubadas ou qualquer coisa que viole as regras do Discord. A key de quem fizer isso pode ser bloqueada.

---

Feito por KTY. Todos os direitos reservados. Este projeto não é oficial da GGMAX, do Discord, da Mojang, do Mercado Pago, do PagBank nem do PayPal.
