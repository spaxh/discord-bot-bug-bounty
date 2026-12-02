# 🐛 Bug Bounty

Programa de recompensa do servidor **[discord.gg/one](https://discord.gg/one)**, do bot e do site.

Achou um erro ou uma falha de segurança? Conte para a gente e ganhe a tag **Bug Bounty** e, conforme a gravidade, moedas e dias de VIP. Cada falha encontrada deixa o servidor mais seguro para todo mundo.

---

## Sumário

1. [Como denunciar](#como-denunciar)
2. [Gravidade e recompensas](#gravidade-e-recompensas)
3. [O que está no programa](#o-que-está-no-programa)
4. [O que não está no programa](#o-que-não-está-no-programa)
5. [Regras](#regras)
6. [Proteção para quem testa](#proteção-para-quem-testa)
7. [Depois de denunciar](#depois-de-denunciar)
8. [Hall da fama](#hall-da-fama)

---

## Como denunciar

| Tipo | Onde | Visibilidade |
|---|---|---|
| 🐞 **Erro simples** (algo quebrado, sem risco) | [Abrir uma issue com o formulário](../../issues/new?template=erro-simples.yml), ou o botão **Erro simples** no canal `🐛・bug-bounty` do Discord, ou a página Bug Bounty do site | Pública |
| 🛡️ **Falha de segurança** | [Relato privado do GitHub](../../security/advisories/new), ou o botão **Falha de segurança** no canal `🐛・bug-bounty`, ou o formulário do site | **Privada** |

> [!CAUTION]
> **Falha de segurança nunca vai em issue pública**, chat, call ou DM para outras pessoas. Uma falha exposta antes da correção pode ser usada contra todo mundo, e a denúncia perde a recompensa.

Os formulários pedem sempre:

- **Resumo** em uma frase;
- **Onde** aconteceu (bot, site, API, servidor);
- **Explicação**: o que aconteceu e o que deveria acontecer;
- **Como reproduzir**, passo a passo;
- **Demonstração**: print, vídeo ou prova de conceito.

Veja [como escrever uma boa denúncia](docs/COMO-DENUNCIAR.md).

## Gravidade e recompensas

| Gravidade | Exemplos | Recompensa |
|---|---|---|
| 🐞 **Erro simples** | Texto errado, botão que não responde, comando que dá erro | Tag **Bug Bounty** |
| 🟢 **Baixa** | Vazamento de informação sem importância; falha difícil de usar | Tag + 300 moedas |
| 🟡 **Média** | Usar comando sem permissão, burlar cooldown, ganhar moedas ou XP sem merecer | Tag + 1.000 moedas |
| 🟠 **Alta** | Mexer em dados, cargos, VIP ou família de outra pessoa; derrubar um sistema | Tag + 3.000 moedas + 15 dias de VIP |
| 🔴 **Crítica** | Virar administrador, apagar canais, obter token ou chave, pagar sem pagar | Tag + 10.000 moedas + 30 dias de VIP |

- Os valores podem mudar, e a tabela atual fica sempre no canal `🐛・bug-bounty`.
- A gravidade final é decidida pela equipe com o [guia de gravidade](docs/GRAVIDADE.md).
- A tag **Bug Bounty** fica para sempre no seu perfil.
- As moedas são da lojinha do servidor.

## O que está no programa

- **O bot**: comandos, painéis, botões, formulários, economia, níveis, VIP, famílias, lojinha, tickets, moderação, proteção.
- **O site e a API**: login, painel, checkout, perfil, compras, páginas públicas.
- **O servidor do Discord**: permissões de canais e cargos, sistemas automáticos (quarentena, anti-nuke, cargos protegidos).

## O que não está no programa

- Falhas do próprio Discord, do GitHub ou de serviços de terceiros: denuncie a eles.
- Engenharia social, phishing ou ataques contra membros e equipe.
- Ataques de negação de serviço (DoS/DDoS), flood, spam e raid.
- Relatórios de ferramentas automáticas sem prova de que a falha existe.
- Falta de "boas práticas" sem impacto real (cabeçalhos, versões, mensagens de erro genéricas).
- Algo que só funciona com acesso físico ao aparelho ou com a conta da vítima já tomada.

## Regras

1. **Teste só na sua conta.** Nada de mexer em dados, cargos, moedas ou mensagens de outras pessoas.
2. **Não derrube nada:** sem spam, flood, raid ou DoS.
3. **Segredo até a correção:** não conte a falha para ninguém até a equipe avisar que foi corrigida.
4. **Quem denuncia primeiro leva.** Denúncia duplicada não recebe recompensa.
5. **Não use a falha** além do necessário para provar que ela existe. Usar em vez de denunciar é punido.
6. Uma falha por denúncia. Várias falhas com a mesma causa contam como uma.
7. Contas com menos de 7 dias e mais de 3 denúncias abertas ao mesmo tempo não são aceitas.

## Proteção para quem testa

Quem segue as regras acima **não é punido por encontrar uma falha**: nada de ban, castigo ou perda de cargo por ter testado. Se, sem querer, você acessar dados de outra pessoa, pare, não guarde nada e conte na denúncia.

## Depois de denunciar

| Etapa | Prazo |
|---|---|
| Recebida (o caso ganha um código, ex.: `BB-0007`) | Na hora |
| 🔎 Em análise | Até 3 dias |
| ✅ Aceita, ♻️ Duplicada ou ❌ Inválida, com o motivo | Até 7 dias |
| 🛠️ Corrigida (falhas de segurança) | Conforme a gravidade: crítica primeiro |

- Cada etapa é avisada **no seu privado do Discord**, por isso deixe o privado aberto.
- A recompensa é paga assim que a denúncia é aceita.
- Quando a falha é corrigida, o canal `🐛・bug-bounty` anuncia quem encontrou e a gravidade, nunca o detalhe.

## Hall da fama

Quem já ajudou a proteger o servidor está no [HALL-DA-FAMA.md](HALL-DA-FAMA.md), no canal `🐛・bug-bounty` e na página Bug Bounty do site.

---

Dúvidas sobre o programa? Abra um ticket no Discord.
