<p align="center"><img src="imagens/icone.png" width="150" alt="Ícone do bot: um gato piscando, com as listras de um toldo de loja na testa"></p>

# Bot de Vendas KTY

Bot de vendas para Discord com Pix, entrega automática e painel no navegador.

Esta página foi escrita pelo vendedor para o suporte da GGMAX e para quem está pensando em comprar. Ela explica como o bot funciona, quais dados ele usa e o que dá para conferir sem depender da nossa palavra.

| Quer saber | Leia |
|---|---|
| Como é uma compra, do clique à entrega | [Vídeo](#veja-funcionando) e [passo a passo com imagens](#a-compra-passo-a-passo) |
| O que o lojista pode personalizar | [docs/personalizacao.md](docs/personalizacao.md) |
| Como funciona o programa de afiliados | [docs/afiliados.md](docs/afiliados.md) |
| Quais dados o bot pega e com quem divide | [docs/dados.md](docs/dados.md) |
| Se dá para confiar, e quais são os limites | [docs/seguranca.md](docs/seguranca.md) |
| Como o código trata pagamento, chaves e permissões | [docs/codigo.md](docs/codigo.md) |
| Como conferir uma reclamação | [Para o suporte](#para-o-suporte) |

Site: <https://botdevendas.duckdns.org>

## Veja funcionando

[![Prévia do vídeo: uma compra no Discord, do clique em Comprar até a avaliação](imagens/video.gif)](https://behamdunirodrigo1-collab.github.io/bot-vendas-discord/video/)

**[Assistir ao vídeo completo, com som (57 segundos)](https://behamdunirodrigo1-collab.github.io/bot-vendas-discord/video/)**

As telas do Discord e do painel são reais, capturadas em uma loja de demonstração. Duas partes são exemplo: o Pix, porque essa loja não tem conta de pagamento conectada e a compra foi aprovada pela equipe, e a cena do Minecraft, que foi desenhada.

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

### A compra, passo a passo

| 1. O cliente vê o anúncio e clica em Comprar | 2. O bot abre um carrinho privado, e o cupom entra na hora |
|---|---|
| ![Canal do Discord com o anúncio de um Cargo VIP por R$ 19,90 e o botão Comprar](imagens/compra-1-anuncio.jpg) | ![Carrinho com o cupom MIAU10 e o total de R$ 17,91](imagens/compra-2-carrinho.jpg) |

| 3. O cliente paga pelo QR Code | 4. O pagamento é confirmado e o produto é entregue |
|---|---|
| ![Mensagem com o QR Code do Pix, o total e o vencimento](imagens/compra-3-pix.jpg) | ![Mensagem de pagamento confirmado com o cargo entregue e o prazo](imagens/compra-4-entrega.jpg) |

| 5. Depois, o bot pede uma nota no privado | 6. A avaliação aparece em um canal da loja |
|---|---|
| ![Pergunta sobre a compra com as cinco estrelas acesas](imagens/compra-5-nota.jpg) | ![Avaliação publicada com cinco estrelas e o comentário](imagens/compra-6-avaliacao.jpg) |

*Imagens de uma loja de demonstração no Discord. A de número 3 é um exemplo: o QR Code não cobra nada. Mensagens antigas da conversa foram cobertas na imagem 5.*

## O que dá para vender

- Keys, contas, textos, links e arquivos
- Cargos do Discord, permanentes ou por prazo
- Itens e VIP em servidor de Minecraft Paper, da versão 1.8.8 à 26.4.1
- Kits com vários produtos
- Serviços, em que o bot cobra e a equipe da loja entrega

O painel também tem estoque, cupons, afiliados, avaliações, suporte ligado ao pedido, convites e backup diário.

![Início do painel com a venda da loja de demonstração](imagens/painel.png)

### O painel por dentro

**Criar um produto.** A prévia ao lado mostra como o anúncio vai ficar no Discord.

![Tela de produto com nome, preço, descrição e a prévia do anúncio](imagens/painel-produto.jpg)

**Acompanhar os pedidos.** Cada compra aparece com cliente, itens, situação e total.

![Lista de pedidos com a situação de cada um](imagens/painel-pedidos.jpg)

**Vender no Minecraft.** O jogador compra pelo comando `/loja` e recebe dentro do jogo.

![Tela do Minecraft com o botão para adicionar um servidor e o nome do plugin](imagens/painel-minecraft.jpg)

<details>
<summary>Mais telas: avaliações e aparência</summary>

![Tela de avaliações com o tempo de espera e as notas recebidas](imagens/painel-avaliacoes.jpg)

![Tela de aparência com as cores e o desfoque do painel](imagens/painel-aparencia.jpg)

</details>

*Os produtos são inventados, e o nome da conta do cliente foi trocado por "cliente".*

## Personalização

Cada anúncio pode ter o próprio estilo, com cor, imagem, textos e botão diferentes. Estes três estão no mesmo canal:

| Cartão com capa | Capa e campos extras | Embed clássico |
|---|---|---|
| ![Anúncio de cargo VIP com banner verde](imagens/estilo-vip.jpg) | ![Anúncio de key com banner roxo](imagens/estilo-key.jpg) | ![Anúncio de kit em embed clássico](imagens/estilo-kit.jpg) |

O lojista também muda as mensagens da compra, o nome, a foto, o banner e a bio do bot no servidor dele, e as cores do painel:

![O mesmo painel em quatro combinações de cores](imagens/cores-painel.jpg)

**[Ver tudo o que dá para personalizar](docs/personalizacao.md)**

## Programa de afiliados

O lojista dá um cupom para cada pessoa que divulga a loja. Quem compra ganha desconto, e o afiliado ganha a comissão que o lojista definiu. Ele acompanha os ganhos e pede o saque por Pix em uma página só dele:

![Página do afiliado com o saldo para sacar, o cupom e as vendas](imagens/afiliado-area.jpg)

Quem paga o afiliado é o lojista. O bot faz a conta e mostra o QR Code, mas não transfere dinheiro. *Os dados da imagem são inventados.*

**[Ver como funciona o programa de afiliados](docs/afiliados.md)**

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

- O código-fonte completo não vai junto. Aqui ficam só [alguns trechos](docs/codigo.md) para consulta.
- A assinatura "Feito por KTY" é fixa.
- Afiliados são pagos pelo lojista. O bot faz a conta e mostra o QR Code, mas não transfere dinheiro.
- O bot não faz reembolso. O lojista devolve pela conta dele.

## Regras de uso

É proibido usar o bot para vender conteúdo ilegal, contas roubadas ou qualquer coisa que viole as regras do Discord. A key de quem fizer isso pode ser bloqueada.

---

Feito por KTY. Todos os direitos reservados. Este projeto não é oficial da GGMAX, do Discord, da Mojang, do Mercado Pago, do PagBank nem do PayPal.
