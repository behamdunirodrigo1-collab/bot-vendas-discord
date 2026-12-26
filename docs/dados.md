# Quais dados o bot usa

Atualizado em 26/12/2026.

O bot **não pede** a senha do Discord, a senha do banco nem o número do cartão. Ele também **não recebe as mensagens** do servidor: a permissão do Discord para ler o conteúdo das mensagens (Message Content) não é usada.

## De quem entra no painel

O login é feito na página do próprio Discord. O bot pede dois acessos:

| Acesso | O que ele mostra | O que fica guardado |
|---|---|---|
| `identify` | Conta do Discord | ID e nome |
| `guilds` | Lista de servidores | Só os servidores em que a pessoa é dona ou administradora |

O e-mail do Discord não é pedido. O acesso ao painel vence em 7 dias.

## De quem compra em uma loja

| Dado | Para quê | Fica guardado? |
|---|---|---|
| ID e nome no Discord | Saber de quem é o pedido e entregar | Sim |
| Produtos, valores, cupom e datas | Histórico da loja | Sim |
| Número e código da cobrança | Conferir o pagamento | Sim |
| Nota e comentário da avaliação | Mostrar no painel e no canal escolhido pela loja | Sim, se a pessoa avaliar |
| Nick do Minecraft | Entregar no jogo | Sim, se usar o Minecraft |
| E-mail, no Mercado Pago | O Mercado Pago exige para criar o Pix | Não. É enviado ao Mercado Pago |
| Nome, e-mail e CPF, no PagBank | O PagBank exige para criar o Pix | Não. É enviado ao PagBank |

Na compra feita dentro do Minecraft, o bot não pede e-mail. Ele envia ao Mercado Pago um endereço criado para aquele pedido.

## Do dono da loja

| Dado | Como fica guardado |
|---|---|
| Chave do Mercado Pago, PagBank ou PayPal | Criptografada. Não volta a aparecer no painel |
| Produtos, estoque, arquivos e configurações | No banco de dados da loja, **sem** criptografia própria |
| Histórico de mudanças no painel | Nome de quem mudou, o que mudou e quando |

## De outras pessoas do servidor

- **Convites:** se o lojista ligar a contagem, o bot guarda ID e nome de quem entrou, quem convidou e as datas de entrada e saída. Vem desligada.
- **Afiliados:** ID, nome, vendas e comissões. A chave Pix do saque fica criptografada e é apagada quando o saque termina. Sobra uma versão com parte escondida.
- **Avise-me:** o ID de quem pediu para saber quando um produto voltar.

## O que o plugin de Minecraft envia

O plugin fala só com o endereço da loja em que foi conectado, por HTTPS. Ele envia:

- versão do plugin e do servidor;
- quantidade de jogadores, limite do servidor e nicks de quem está online;
- resultado das entregas;
- o que o jogador ou o dono faz nos menus da loja, como produto escolhido, cupom e produtos editados.

Ele não envia o chat do jogo, arquivos do servidor nem senhas. O texto digitado no chat só é usado quando o próprio plugin faz uma pergunta, como o código do cupom.

## Com quem os dados são divididos

| Serviço | O que recebe |
|---|---|
| Discord | Mensagens, canais, cargos e entregas do bot |
| Mercado Pago ou PagBank | Valor, número do pedido e os dados do pagador citados acima |
| PayPal, se a loja ligar | Valor, número do pedido e nome da loja |
| Google Fonts | O navegador de quem abre o site baixa a letra de lá, então o Google vê o IP do visitante |

O dono da loja e os administradores do servidor dele veem os pedidos daquela loja. Uma loja não vê os dados da outra. O bot não tem anúncios nem ferramenta de rastreamento, e os dados não são vendidos.

## Por quanto tempo

| Dado | Prazo |
|---|---|
| Acesso ao painel | 7 dias |
| Registro de acessos do site, com IP | 14 dias |
| Código para ligar o nick ao Discord | 10 minutos |
| Backups da loja | Um por dia. Ficam os 7 mais novos, e o lojista pode mudar esse número |
| Pedidos, avaliações e configurações | Sem prazo automático |

O painel ainda não tem um botão para apagar todos os dados de uma pessoa ou de uma loja. Hoje isso só pode ser feito à mão pelo dono do bot.
