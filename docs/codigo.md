# Trechos do código

Estes trechos saíram do código que está no ar, sem edição. Cada um responde a uma dúvida comum. O código completo continua fechado.

**O que isto não prova:** um texto nesta página não garante o que roda no servidor. Por isso, quando dá, cada item traz um jeito de conferir por fora.

## 1. O bot pede Administrador?

Não. Esta é a lista completa do que o link de convite pede:

```js
const PERMISSIONS = [
  P.ViewChannel, P.SendMessages, P.EmbedLinks, P.AttachFiles, P.ReadMessageHistory, P.ManageMessages, P.ManageChannels, P.ManageRoles, P.ManageGuild,
].reduce((sum, flag) => sum | flag, 0n);
```

Em português: ver canais, enviar mensagens, links e arquivos, ver histórico, gerenciar mensagens, canais, cargos e servidor. O motivo de cada uma está em [Dá para confiar?](seguranca.md#por-que-o-bot-pede-cada-permissão).

**Como conferir:** o Discord mostra a mesma lista antes de adicionar o bot.

## 2. O bot lê as conversas do servidor?

Não. Ele só se inscreve nos avisos de servidor, convites e membros. Para receber mensagens dos canais, precisaria pedir também `GuildMessages`, que não está na lista:

```js
const intents = complete ? [G.Guilds, G.GuildInvites, G.GuildMembers] : [G.Guilds, G.GuildInvites];
```

A permissão de ver histórico, por si só, permitiria buscar mensagens. O bot usa para achar as que ele mesmo enviou, pelo número que guardou de cada uma, e atualizar anúncios e carrinhos:

```js
return channel && record.message_id ? channel.messages.fetch(record.message_id).catch(() => null) : null;
```

## 3. O site vê a senha do Discord?

Não. O login acontece em `discord.com`, e o site pede só dois acessos: `identify` (conta) e `guilds` (lista de servidores).

```js
const query = new URLSearchParams({ client_id: env.clientId, response_type: 'code', scope: 'identify guilds', redirect_uri: `${env.baseUrl}/auth/callback`, state });
```

Da resposta do Discord, ficam o ID, o nome e os servidores que a pessoa administra:

```js
return { id: user.id, name: user.global_name ?? user.username, guilds: guilds.filter(managed).map(({ id, name }) => ({ id, name })) };
```

**Como conferir:** a tela de login do Discord mostra os acessos pedidos. E-mail e mensagens não aparecem.

## 4. O vendedor do bot fica com parte das vendas?

Não. A cobrança é criada com a chave do próprio lojista. O Mercado Pago tem um campo para cobrar comissão, o `application_fee`, e ele não é usado:

```js
const payment = await withNotice(noticeUrl(order.id), (notice) => call('/v1/payments', 'POST', {
  transaction_amount: order.total / 100,
  payment_method_id: 'pix',
  description: `Pedido ${order.id}`.slice(0, 60),
  external_reference: referenceOf(shop, order),
  date_of_expiration: new Date(order.expires_at).toISOString().replace('Z', '+00:00'),
  payer: { email },
  ...(notice && { notification_url: notice }),
}));
```

**Como conferir:** o extrato do lojista no Mercado Pago mostra o valor da venda e as taxas cobradas.

## 5. Dá para enganar o bot com um pagamento falso?

O bot não aceita comprovante. Ele pergunta ao Mercado Pago e compara o número do pedido e o valor:

```js
async status(order) {
  const payment = await call(`/v1/payments/${encodeURIComponent(order.payment_id)}`, 'GET');
  const matches = payment.external_reference === referenceOf(shop, order) && Math.round(payment.transaction_amount * 100) === order.total;
  if (payment.status === 'approved') return matches ? 'approved' : 'mismatch';
  return ['cancelled', 'rejected'].includes(payment.status) ? 'closed' : 'waiting';
},
```

Se o valor ou o pedido não baterem, a compra é cancelada e nada é entregue:

```js
if (state === 'mismatch') {
  await app.orders.close(id, 'cancelled');
  await app.log('Pagamento com valor diferente', `O pagamento ${order.payment_id} não confere com o pedido #${id}. Nada foi entregue. Confira no ${providerName(order)}.`);
  return 'cancelled';
}
```

A equipe da loja também pode aprovar um pedido à mão. Nesse caso, quem confere o pagamento é ela.

## 6. A mesma key pode ser entregue para duas pessoas?

O banco de dados trava as keys enquanto separa uma para o pedido. Outra compra no mesmo instante precisa esperar e só enxerga as que sobraram:

```js
if (item.kind === 'stock') {
  const free = await db.all('SELECT id FROM stock WHERE product_id = ? AND order_id IS NULL ORDER BY id LIMIT ? FOR UPDATE', item.product_id, item.quantity);
  if (free.length < item.quantity) return false;
  const { changes } = await db.run('UPDATE stock SET order_id = ? WHERE order_id IS NULL AND id IN (?)', orderId, free.map((entry) => entry.id));
  return changes === item.quantity;
}
```

Ao cadastrar o estoque, o bot também ignora keys repetidas no mesmo produto. Se o lojista colocar a mesma key em dois produtos, ou já tiver vendido ela por fora, o bot não tem como saber.

## 7. Como a chave do Mercado Pago é guardada?

Criptografada com AES-256-GCM. O segredo que abre fica no servidor, fora do banco de dados:

```js
function seal(value) {
  const iv = crypto.randomBytes(12);
  const cipher = crypto.createCipheriv('aes-256-gcm', keys[0], iv);
  const data = Buffer.concat([cipher.update(value, 'utf8'), cipher.final()]);
  return [iv, cipher.getAuthTag(), data].map((part) => part.toString('base64'));
}
```

Isso protege se alguém copiar só o banco de dados. **Não protege de quem administra o servidor**, que somos nós.

## 8. O plugin de Minecraft executa qualquer comando?

Não. Antes de executar, ele confere o nick, o tamanho e o nome do comando:

```java
String problem(Task task) {
    if (!task.player.isEmpty() && !PLAYER.matcher(task.player).matches()) {
        return "O nick recebido não é válido.";
    }
    if (task.command.isEmpty() || task.command.length() > MAX_LENGTH || CONTROL.matcher(task.command).find()) {
        return "O comando recebido não é válido.";
    }
    String name = forbiddenIn(task.command);
    return name == null ? null : "O plugin não executa o comando " + name + ".";
}
```

A lista de comandos bloqueados inclui `op`, `stop` e `whitelist`, entre outros. Ela não cobre todos os comandos perigosos que existem, porque cada servidor tem os próprios plugins.

---

Voltar para [Dá para confiar?](seguranca.md) ou para a [página inicial](../README.md).
