# Dá para confiar?

Este texto foi escrito por quem vende o bot, então não é uma avaliação independente. Por isso ele separa o que você mesmo consegue conferir, o que depende da nossa palavra e quais são os limites.

## O que dá para conferir sem acreditar na gente

1. **Permissões.** Ao adicionar o bot, o Discord mostra a lista completa. **Administrador** não está nela.
2. **Login.** A senha é digitada em `discord.com`, nunca no nosso site. A tela do Discord mostra os dois acessos pedidos: conta e lista de servidores.
3. **Destino do dinheiro.** Antes de confirmar o Pix, o aplicativo do banco mostra quem recebe. Deve ser o dono da loja ou a empresa de pagamento que ele usa.
4. **Entrega.** Uma compra de teste de R$ 1,00 mostra o caminho inteiro.
5. **Saída.** O lojista pode remover o bot do servidor e cancelar a chave no site do Mercado Pago, do PagBank ou do PayPal, sem depender de nós.

## Por que o bot pede cada permissão

| Permissão | Uso |
|---|---|
| Ver canais, enviar mensagens, links e arquivos | Publicar anúncios e entregar compras |
| Ver histórico e gerenciar mensagens | Achar, atualizar e apagar as mensagens da loja |
| Gerenciar canais | Criar e apagar os carrinhos e atendimentos |
| Gerenciar cargos | Entregar cargos comprados. Só alcança cargos abaixo do cargo do bot |
| Gerenciar servidor | Ver os convites usados. Sem ela, a loja funciona, mas a contagem de convites não |

## Proteções que existem

- O site usa HTTPS.
- As chaves de pagamento são criptografadas com AES-256-GCM.
- Cada loja tem um banco de dados separado.
- O banco de dados não aceita conexão de fora do servidor.
- O bot roda com um usuário sem poderes de administrador na máquina.
- Só o dono da loja ou do servidor troca a conta que recebe, e a troca fica no histórico.
- O bot confere no serviço de pagamento a situação, o valor e o número do pedido antes de entregar.
- Uma key do estoque é reservada para um pedido só, mesmo com duas compras no mesmo instante.
- Tentativas repetidas de adivinhar keys são bloqueadas por um tempo.
- O plugin de Minecraft recusa comandos perigosos conhecidos, como `op`, `stop` e `whitelist`.

![Tela de pagamentos: a chave não aparece depois de salva](../imagens/pagamentos.png)

## Limites que você precisa conhecer

- **Nós administramos o servidor.** As chaves ficam criptografadas, mas a máquina que as usa é nossa. Na prática, quem administra o servidor tem como acessar os dados das lojas. É preciso confiar no vendedor, como em qualquer serviço hospedado.
- **A chave do Mercado Pago é poderosa.** Ela dá acesso amplo à conta. O bot usa para ver o nome da conta e para criar, consultar e cancelar cobranças. Crie uma aplicação só para o bot, assim dá para cancelar sem afetar o resto.
- **O código é fechado.** Nenhuma empresa independente revisou o bot.
- **Um bot atende todas as lojas.** Se ele ou o servidor cair, todas param até voltar. Não há garantia de tempo no ar.
- **Os backups ficam no mesmo servidor.** O lojista pode baixar uma cópia pelo painel, e deveria fazer isso de vez em quando.
- **O plugin executa comandos no console.** Quem controla a conta do lojista escolhe esses comandos. A lista de bloqueio ajuda, mas não cobre tudo. Use verificação em duas etapas no Discord.
- **PayPal aceita disputa.** O comprador pode pedir o dinheiro de volta depois de receber. No Pix o risco é menor, mas existe a contestação por golpe.
- **O bot não garante as lojas.** Cada lojista responde pelo que vende.

Nenhum sistema é totalmente à prova de invasão. Se você achar uma falha, avise o vendedor em particular pelo chat da GGMAX, sem publicar os detalhes.

## O que já foi testado

Situação em 26/12/2026:

| Parte | Situação |
|---|---|
| Testes automáticos | 114, todos passando |
| Pix pelo Mercado Pago | Compras reais de valor baixo, no Discord e dentro do Minecraft |
| Plugin de Minecraft | Testado em servidores Paper 1.8.8, 1.16.5, 1.21.11 e 26.4.1 |
| Pix pelo PagBank | Só em simulação. Falta uma compra real |
| PayPal | Só em simulação. Falta uma compra real |

Na compra real mais recente, o pedido foi confirmado no mesmo segundo em que o aviso do Mercado Pago chegou, e o item foi entregue no jogo 5 segundos depois.
