<!-- header:start -->
<p align="center"><img src="docs/images/banner.png" alt="kcd2-coop" width="100%"></p>

<p align="center">
  <a href="https://github.com/ImmortalSouull/kcd2-coop/releases/latest"><img alt="Download" src="https://img.shields.io/github/v/release/ImmortalSouull/kcd2-coop?style=for-the-badge&color=7a2420&label=version"></a>
  <img alt="Game" src="https://img.shields.io/badge/game-Kingdom%20Come:%20Deliverance%20II-26262c?style=for-the-badge">
  <a href="https://www.nexusmods.com/kingdomcomedeliverance2/mods/4073"><img alt="Nexus Mods" src="https://img.shields.io/badge/Nexus-Mods-26262c?style=for-the-badge"></a>
  <a href="https://github.com/ImmortalSouull"><img alt="Author" src="https://img.shields.io/badge/by-ImmortalSouull-26262c?style=for-the-badge"></a>
</p>
<!-- header:end -->

[English](README.md) · [Русский](README.ru.md) · [Polski](README.pl.md) · [Deutsch](README.de.md) · [Español](README.es.md) · **Português (BR)** · [简体中文](README.zh-CN.md)

**Kingdom Come Co-Deliverance 2** — cooperativo para **Kingdom Come: Deliverance II**: explorem a Boêmia juntos, até 4 jogadores. **A história principal ainda não é compartilhada:** cada um joga no seu próprio jogo.

> **Beta (v0.1.28) — pode ter bugs.** Explorem a Boêmia juntos: até 4 jogadores veem uns aos outros andar, correr,
> agachar, cavalgar, lutar (ataques e bloqueios são replicados) e usar as próprias roupas. NPCs e animais por perto são
> compartilhados, o saque de baús e corpos pode ser compartilhado, a experiência é dividida com amigos próximos,
> dormir/esperar e a viagem rápida funcionam em grupo, marcações e a bússola mostram onde estão seus amigos. As missões
> secundárias do anfitrião podem avançar também no seu jogo (novo, desligado até você ligar no F7); a história principal
> e os saves ainda não são compartilhados. Relatos da beta ajudam muito: aperte F7 ou escreva na página do Nexus.

## O que já funciona
- Até 4 jogadores. Entre por convite da Steam ou por um código curto de lobby, inclusive no meio da partida.
- Um só mundo ao redor de vocês: NPCs, animais, inimigos e saque são compartilhados com os amigos por perto.
- As missões secundárias do anfitrião podem avançar também no seu jogo (desligado até você ligar no F7).
- Escolhas de diálogo por votação com os amigos que estão perto.
- Se o host sair, outro jogador assume.
- HUD realista: sem barras de vida sobre os amigos, nomes só de perto.
- Seus saves estão seguros: não dá para salvar enquanto você está no jogo de um amigo. Para manter o que fez lá, saia primeiro da sessão e depois salve. Com as missões secundárias do anfitrião ligadas isso não funciona: salvar continua bloqueado até você carregar um save.

## O que ainda falta, mas está planejado
- Uma história principal compartilhada. Até lá, cada jogador faz as missões principais no seu próprio jogo e vê avisos curtos do que o anfitrião faz.
- Cenas juntos, com um cronômetro de "esperar todos".
- Seu próprio personagem ou um companheiro da história em vez de uma cópia do Henry.
- Uma lista de jogos públicos para escolher.
- Um espaço de save cooperativo separado.
- Uma verificação de itens e dinheiro que aparecem do nada.

## Instalação
1. Baixe a versão mais recente e descompacte em qualquer lugar.
2. Execute `install.bat` (ele encontra o jogo pela Steam).
3. Inicie o jogo pela Steam normalmente.

Desinstalar: `uninstall.bat`. Seus saves não são tocados.

## Como jogar (por enquanto)
Abra o console com `~`:
- `coop_host` cria uma sessão só para amigos (`coop_host public` para a lista pública), `coop_invite` abre a janela de convite da Steam.
- `coop_join CÓDIGO` entra com o código que o host vê.
- `coop_status` · `coop_leave`.

Menu cooperativo: aperte **F7** (hospedar, convidar, entrar com código, sair, voz). O menu e os avisos seguem o idioma do jogo.
Marcação: o **botão do meio do mouse** marca para todos o que você está olhando. Parceiros distantes aparecem sob a bússola.
Dormir / esperar (**T** ou uma cama): o tempo só avança quando todos confirmam; o último a confirmar inicia para todos.
Viagem rápida: parceiros que estavam ao seu lado podem apertar **F8** em até 30 s para seguir.
Dados: fique ao lado de um parceiro, **F7** → "Jogar dados com ..." (regras do jogo, aposta opcional).
Corrida: fique ao lado de um parceiro, **F7** → "Corrida com ..." (a pé ou a cavalo, até uma vila próxima ou um lugar que você marcou, aposta opcional; a chegada aparece sob a bússola).
Conversar com um amigo: chegue perto de um parceiro e aperte **E** no aviso "Conversar" do jogo: direto da conversa dá para dar dinheiro ou um item, jogar dados ou apostar uma corrida. Troca: "Troca com ..." (na conversa ou no **F7**): os dois oferecem itens e dinheiro, os dois concordam e tudo troca de mãos.
Vantagens de equipe: um ramo "Companheirismo" que só cresce jogando juntos (lutar com um amigo perto, dados e corridas, levantar um parceiro, tempo juntos): 8 níveis, uma vantagem por nível, escolhida em **F7** → "Companheirismo". Viagem rápida juntos: uma regra do anfitrião em **F7** ("Viagem rápida: juntos", com votação se houver outros jogadores) leva junto todos a até 30 m.
Arco e flecha: num campo de tiro (o acampamento de Zikmund, Bylany perto de Kutná Hora, ...) fique ao lado de um parceiro, **F7** → "Arco e flecha com ..." (a pé ou a cavalo, 5 ou 10 flechas, aposta opcional; pontuação do torneio do jogo: 5 no centro, 2 no anel interno, 1 no alvo).
Conversas: os outros veem com quem você fala e podem falar com a mesma pessoa ao mesmo tempo, porque cada um tem a própria história. (Se as missões secundárias do anfitrião estiverem ligadas no seu jogo, o NPC com quem o anfitrião fala fica livre quando ele termina.)
Respostas nos diálogos: parceiros a até 30 m votam na resposta (**F7**; quem fala também pode apertar **1-9**); vence a maioria. Cada resposta mostra quem a escolheu.
NPCs desacordados: um NPC nocauteado no jogo de um amigo também fica desacordado no seu e se levanta junto; se você nocautear um NPC perto de um amigo, ele cai no jogo dele também.
Missões secundárias do anfitrião: ligue no **F7** "Missões secundárias do anfitrião" e as missões secundárias do anfitrião começam, avançam e terminam também no seu jogo, com os avisos e o diário do próprio jogo. O que você já terminou continua terminado. Seus saves continuam seus: depois disso não dá para salvar até carregar um save. Sem a opção, e na história principal, você vê avisos curtos do que o anfitrião faz. Quando uma missão paga, o anfitrião encontra no **F7** "Parte da recompensa" e pode dar a cada amigo ao seu lado uma parte igual.
Lutas: os golpes de um amigo num inimigo contam no jogo de todos, um inimigo morto por um jogador cai morto no mesmo lugar em todas as telas, e um corpo tem o mesmo saque para todos. Se você for derrubado: fica fora de combate por 60 s, os golpes não te ferem mais e um amigo ao lado pode te levantar (depois, 5 s de proteção). Os inimigos agora também atacam seus amigos: numa luta eles se dividem entre todos os jogadores que estão de pé, e uma luta no jogo de um jogador começa também no dos outros. Os inimigos geralmente lutam contra o mesmo jogador em todas as telas, então ficam mais ou menos no mesmo lugar para todos; um inimigo de um acampamento ainda pode se acalmar em uma tela enquanto luta em outra. Ainda não compartilhado: os golpes em si, cada jogo mostra os seus.

Chat: aperte **Y**, digite, **Enter** envia, **Esc** cancela.

## Relatórios de erros
Quando o mod trava ou encontra um erro, ele envia um relatório (pilha de chamadas, versão do jogo e do mod, sem dados
pessoais) para que possa ser corrigido. Para desligar, coloque isto em `Bin\Win64MasterMasterSteamPGO\co_deliverance.ini`:
```
[telemetry]
send_reports=0
```

## Requisitos
Kingdom Come: Deliverance II na Steam (versão do jogo 1.5.6). Todos precisam da mesma versão do mod.
Versões antigas do jogo (ex.: 1.5.0) não são suportadas: atualize o jogo. Se `coop_host` responder que o mod não está ativo, falta o `dinput8.dll` ou a versão do jogo não serve: veja `Bin\Win64MasterMasterSteamPGO\co_deliverance.log`.

## Licença
© 2026 ImmortalSouull. Todos os direitos reservados — este mod **não é de código aberto**. Ele é publicado só aqui no GitHub e no [Nexus Mods](https://www.nexusmods.com/kingdomcomedeliverance2/mods/4073). Você pode jogá-lo, mostrá-lo em vídeos e lives (cite o mod, seu autor ImmortalSouull e a página de onde o baixou, com link) e adicioná-lo a coleções do Nexus. Reenvios, versões modificadas, traduções e reutilização do código precisam da minha permissão — Discord: **immortal_souul**. Termos completos: [LICENSE](LICENSE); partes de terceiros: [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
