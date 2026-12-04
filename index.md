<!--
Spec 004 (T09; RN-12, RN-13; D4, D15). O texto revisado da política de privacidade. Na T10, o Lucas o
copia para o repositório público da página, troca [E-MAIL DE SUPORTE] pelo e-mail de suporte e liga o
GitHub Pages. O e-mail nunca entra neste repositório (P55.2). Este comentário não vai para a página.
-->

# Política de privacidade do Oryon Merco

Última atualização: 4 de dezembro de 2026.

O Oryon Merco é um aplicativo de consulta para os funcionários de uma loja. Ele mostra as vendas e o
estoque da loja a quem tem um usuário criado por ela. Esta página explica quais dados pessoais o
aplicativo usa, para quê, e como pedir a exclusão.

## O que o aplicativo coleta

- **O e-mail do seu usuário**, para você entrar no aplicativo. Ele fica no Amazon Cognito, o serviço de
  login da Amazon Web Services (AWS), na região de São Paulo, junto com a sua senha (guardada de forma
  cifrada pelo próprio Cognito, que nem a loja consegue ler) e o seu grupo de acesso.
- O segundo fator do login é um código de um aplicativo autenticador. O aplicativo **não pede o seu
  telefone**.

Mais nada é coletado: o aplicativo não tem anúncios, não faz análise de uso, não rastreia você em
outros aplicativos ou sites e não usa a sua localização.

## O que fica no seu celular

- **A sessão do login** (os códigos que mantêm você conectado), no cofre do próprio celular (as
  Chaves do iPhone ou o armazenamento seguro do Android). Ela é apagada quando você toca em "Sair".
- **As consultas não ficam guardadas:** as vendas e o estoque aparecem na tela e somem quando o
  aplicativo é fechado.
- **A câmera** só é usada, com a sua permissão, para ler o código de barras de um produto na busca. A
  imagem não é gravada nem enviada; só o número lido vai para a busca.

## O que o servidor registra

Para saber se o serviço funciona, o servidor da loja, também na AWS em São Paulo, registra cada
consulta: **qual consulta foi feita** (por exemplo, "resumo de vendas"), **se deu certo** e **quanto
tempo levou**. O registro **não leva o seu usuário nem o seu e-mail**, nem os dados consultados, e é
apagado automaticamente em **30 dias**.

## Com quem os dados são compartilhados

**Com ninguém.** Os dados não são vendidos, alugados nem compartilhados. A AWS guarda o login e o
servidor como prestadora de serviço da loja, sem usar os dados para outro fim.

## Modo de demonstração

O botão "Ver demonstração", na primeira tela, abre o aplicativo com dados fictícios, guardados no
próprio aplicativo. Nele, nada é enviado para a internet e nenhum dado pessoal é usado.

## Os seus direitos e a exclusão

Pela Lei Geral de Proteção de Dados (Lei nº 13.709/2018), você pode pedir para ver, corrigir ou
excluir os seus dados. Para pedir a exclusão do seu usuário, ou tirar qualquer dúvida sobre esta
política, escreva para **[E-MAIL DE SUPORTE]**. O usuário e o e-mail são excluídos do Cognito em até
30 dias depois do pedido; os registros do servidor, que não levam o seu usuário, somem sozinhos em 30
dias.

Ao sair da loja, o seu usuário é desativado e excluído da mesma forma.

## Mudanças nesta política

Se esta política mudar, a data no topo desta página muda junto, e as mudanças valem a partir da
próxima versão do aplicativo.
