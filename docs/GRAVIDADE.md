# Guia de gravidade

A equipe decide a gravidade olhando duas coisas:

- **Impacto:** o que dá para fazer com a falha e quantas pessoas ela atinge.
- **Facilidade:** quanto esforço, permissão ou sorte a falha exige.

A gravidade final costuma ser a do **impacto**. Ela desce um nível quando a falha é muito difícil de usar e sobe um nível quando qualquer pessoa usa em segundos.

## 🐞 Erro simples

Algo não funciona como deveria, mas **ninguém ganha nada** com isso.

- Texto errado ou cortado, emoji quebrado, imagem que não carrega.
- Botão que não responde, comando que dá "Algo deu errado".
- Página do site com layout quebrado no celular.

## 🟢 Baixa

Falha de segurança com **impacto pequeno** ou **muito difícil** de usar.

- Ver uma informação que não é secreta, mas não deveria aparecer (ex.: nome de um canal privado).
- Burlar um limite só uma vez, sem ganho real.
- Algo que depende de a vítima fazer vários passos estranhos.

## 🟡 Média

**Contorna uma regra** do servidor ou do bot.

- Usar um comando ou botão sem ter o cargo ou a permissão.
- Burlar cooldown, limite diário ou anti-ocioso da lojinha.
- Ganhar moedas, XP ou horas em call sem merecer.
- Entrar numa call ou ver um canal que deveria estar trancado.

## 🟠 Alta

**Mexe com o que é dos outros** ou derruba um sistema.

- Ver dados privados de outra pessoa (compras, histórico, denúncias, tickets).
- Mudar cargos, VIP, família, sala ou moedas de outra pessoa.
- Fazer o bot parar de responder ou travar um sistema para todo mundo.
- Contornar a quarentena, o anti-raid ou a moderação automática.

## 🔴 Crítica

**Controle** do servidor, do bot ou de pagamentos.

- Virar administrador ou ganhar permissões perigosas.
- Apagar, criar ou mudar canais e cargos em massa.
- Obter token do bot, chaves, senhas ou a sessão de outra pessoa no site.
- Ativar VIP, família ou qualquer compra sem pagar.
- Executar código no bot ou na API.

## Casos especiais

- **Corrente de falhas:** várias falhas pequenas que juntas dão um impacto grande contam pela gravidade final da corrente.
- **Duplicada:** vale a primeira denúncia recebida, pela hora do formulário.
- **Mesma causa:** várias falhas com a mesma causa contam como uma, pela maior gravidade.
- **Já conhecida:** uma falha que a equipe já estava corrigindo conta como duplicada, mas é registrada no seu histórico.
