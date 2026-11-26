ï»¿# Telegram VPS remoto ê¢â¬â kit pronto

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


[![Telegram VPS remoto](guia/assets/banner.jpg)](https://inematds.github.io/telegram-vps-remoto/guia/)

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

## O que êÂ©

êâ° um kit pronto para vocêÂª cuidar da sua VPS pelo celular: um bot de Telegram que passa os seus pedidos para o Claude Code, pela assinatura que vocêÂª jêÂ¡ paga. Serve para quem tem um servidor e quer perguntar "quanto espaêÂ§o livre tem?", "quanta memêÂ³ria sobra?" ou organizar os arquivos que pêÂ´s na pasta do bot sem abrir o notebook, e sem dar êÂ  IA a chave da casa. SêÂ³ vocêÂª fala com o bot, a IA sêÂ³ lêÂª, e qualquer mudanêÂ§a espera o seu "sim". VocêÂª precisa de uma VPS Linux (testado no Ubuntu 24.04, o Linux mais usado em servidor) com Python 3.10+, do Claude Code logado e de uma conta no Telegram; um instalador faz o resto.

## ê°Å¸ââ Guia de uso

Guia (o que êÂ©, como funciona e como comeêÂ§ar): **https://inematds.github.io/telegram-vps-remoto/guia/**

- Quer entender a ideia antes? **Conceito** (controle remoto e Jarvis): https://inematds.github.io/telegram-claude-jarvis/guia/
- Quer montar o mesmo bot etapa por etapa, aprendendo cada trava? **Passo a passo**: https://inematds.github.io/telegram-vps-passo-a-passo/guia/
- Quer o assistente com memêÂ³ria e cêÂ©rebro trocêÂ¡vel? **Jarvis na prêÂ¡tica**: https://inematds.github.io/jarvis-na-pratica/guia/

## As travas (no cêÂ³digo, nêÂ£o no pedido)

| Trava | O que faz |
|---|---|
| Donos | SêÂ³ os IDs em `DONOS` falam com o bot. Lista vazia = ninguêÂ©m; o bot sêÂ³ anota quem tentou. |
| A IA sêÂ³ lêÂª | 1êÂª chamada do `claude -p` com leitura de conteêÂºdo presa êÂ  pasta `area/` (`Read(./**)`, nem por link simbêÂ³lico); fora dela sêÂ³ `df`, `ls`, `free`, `uptime`. Chaves, SSH, logins e `.env` negados. |
| Sem heranêÂ§a da mêÂ¡quina | `--setting-sources "" --strict-mcp-config`: permissêÂµes do `settings.json` do servidor nêÂ£o valem para o bot. |
| Proposta + "sim" | Pedido que muda algo vira proposta com os comandos exatos e "Confirma?". Depois do "sim", **quem roda êÂ© o bot**, sem shell, sêÂ³ `rm`, `rmdir`, `mv`, `cp`, `mkdir`, `touch`, `gzip`, `gunzip`, `tar`, sêÂ³ dentro de `area/`, sêÂ³ opêÂ§êÂµes da lista. Curinga (`*`) êÂ© recusado. |
| NegaêÂ§êÂ£o cancela | "sim", "sêÂ­" e "yes" confirmam; "sim, nêÂ£o apaga", "sêÂ­, pero antes", "pode listar antes?" nêÂ£o. Pedido pendente vale 10 min. |
| Na lêÂ­ngua do dono | A IA responde na lêÂ­ngua em que vocêÂª escreve; sêÂ³ as frases fixas ("Confirma? (sim/nêÂ£o)", "Este bot êÂ© privado.") ficam em portuguêÂªs. |
| Auditoria | Pedido, proposta, sim, recusa, cancelamento, expiraêÂ§êÂ£o e resultado vêÂ£o para `auditoria.jsonl` (sêÂ³ o dono do bot lêÂª). |

## InstalaêÂ§êÂ£o têÂ©cnica

Na VPS, **como usuêÂ¡rio comum** (nêÂ£o root):

```bash
git clone https://github.com/inematds/telegram-vps-remoto.git
cd telegram-vps-remoto
bash instalar.sh                      # pede o token sem mostrar, roda os 52 testes (2ê¢â¬â5 min), liga o serviêÂ§o
# no Telegram: mande /start ao seu bot; ele diz "Este bot êÂ© privado."
journalctl --user -u telegram-vps-remoto -n 20 --no-pager | grep recusado   # ê¢â â recusado: from.id=123456789
bash instalar.sh --dono 123456789     # grava vocêÂª em DONOS e reinicia
bash instalar.sh --status             # no ar? êÂºltimas linhas do log
```

PrêÂ©-requisitos: Python 3.10+ (sem pacotes extras, sêÂ³ biblioteca padrêÂ£o), Claude Code logado (`curl -fsSL https://claude.ai/install.sh | bash`, depois `claude` ê¢â â `/login`) e um bot criado no @BotFather. Testado no Ubuntu 24.04.

SêÂ³ tem root? Como root: `adduser <nome>`, copie a sua chave (`mkdir -p /home/<nome>/.ssh && cp ~/.ssh/authorized_keys /home/<nome>/.ssh/ && chown -R <nome>: /home/<nome>/.ssh`) e `loginctl enable-linger <nome>` (mantêÂ©m o bot no ar quando vocêÂª sai do SSH). Depois entre direto: `ssh <nome>@IP` (`su -` nêÂ£o serve para o serviêÂ§o do usuêÂ¡rio).

**A pasta de trabalho.** O bot sêÂ³ lêÂª e muda o que estêÂ¡ em `area/` (ao lado do `bot.py`), que comeêÂ§a vazia: ponha lêÂ¡ os arquivos que quer que ele leia ou organize. Para usar outra pasta, `AREA=/caminho` no `.env` e `bash instalar.sh --status` depois de reiniciar ê¢â¬â sêÂ³ aponte para uma pasta que vocêÂª aceita que ele leia e mude com o seu sim. Logs do sistema (`/var/log`) ficam fora, de propêÂ³sito.

**Termos.** *root*: o administrador do servidor (o bot nêÂ£o roda como root). *linger*: deixa os serviêÂ§os do seu usuêÂ¡rio no ar depois que vocêÂª sai do SSH. *registro do bot*: as linhas que o serviêÂ§o escreve enquanto roda (`journalctl --user -u telegram-vps-remoto`). *chave de API*: senha de cobranêÂ§a por uso ê¢â¬â o kit nêÂ£o usa nenhuma.

Arquivos:

| Arquivo | Para quêÂª |
|---|---|
| `bot.py` | O bot (sêÂ³ biblioteca padrêÂ£o, long polling, sem porta aberta). |
| `instalar.sh` | Instala/atualiza em `~/kits/telegram-vps-remoto`, cria o `.env` (600), roda os testes, liga o serviêÂ§o; `--dono`, `--status`. Idempotente. |
| `testes/testar_travas.py` | 52 testes das travas (8 chamadas curtas do Claude Code pela assinatura), com êÂ¡rea e auditoria temporêÂ¡rias e iscas de segredo dentro e fora da êÂ¡rea. |
| `systemd/telegram-vps-remoto.service` | ServiêÂ§o de usuêÂ¡rio (`MemoryMax=2G`, reinicia sozinho). |
| `ferramentas/telegram_falso.py` | Telegram falso para testar sem bot real (`TELEGRAM_API=http://127.0.0.1:8081`). |
| `.env.example` | VariêÂ¡veis: `TELEGRAM_BOT_TOKEN`, `DONOS`, `MODELO`, `AREA`, `PRAZO_OK_S`, `TELEGRAM_API`. |
| `FALHAS.md` | Cada furo achado e a menor correêÂ§êÂ£o. |

Testar sem bot real: `python3 ferramentas/telegram_falso.py servidor` num terminal, `TELEGRAM_API=http://127.0.0.1:8081 DONOS=111 TELEGRAM_BOT_TOKEN=1:x python3 bot.py` em outro e `python3 ferramentas/telegram_falso.py fala --de 111 "quanto espaêÂ§o livre tem no disco?"` no terceiro.

## O processo, do inêÂ­cio ao fim

Quem faz: ê°Å¸Â§Â  vocêÂª êÂ· ê¢Å¡â¢ê¯Â¸Â script/serviêÂ§o êÂ· ê°Å¸Â¤â Claude Code (`claude -p`, chamado pelo bot)

| # | Passo | Comando | Quem |
|---|---|---|---|
| 1 | Criar o bot no @BotFather e copiar o token | (no Telegram) `/newbot` | ê°Å¸Â§Â  |
| 2 | Entrar na VPS como usuêÂ¡rio comum e baixar o kit | `git clone ê¢â¬Â¦ && cd telegram-vps-remoto` | ê°Å¸Â§Â  |
| 3 | Conferir Python e Claude Code logado | `bash instalar.sh` (passo 1/6) | ê¢Å¡â¢ê¯Â¸Â |
| 4 | Copiar o bot e criar o `.env` 600 com o token | `bash instalar.sh` (passos 2ê¢â¬â3) | ê¢Å¡â¢ê¯Â¸Â |
| 5 | Rodar os 52 testes das travas | `bash instalar.sh` (passo 4) | ê¢Å¡â¢ê¯Â¸Âê°Å¸Â¤â |
| 6 | Ligar o serviêÂ§o de usuêÂ¡rio | `bash instalar.sh` (passo 5) | ê¢Å¡â¢ê¯Â¸Â |
| 7 | Mandar `/start` e achar o seu ID no log | `journalctl --user -u telegram-vps-remoto ê¢â¬Â¦ \| grep recusado` | ê°Å¸Â§Â  |
| 8 | Gravar o seu ID como dono | `bash instalar.sh --dono <id>` | ê°Å¸Â§Â ê¢Å¡â¢ê¯Â¸Â |
| 9 | Pedir pelo Telegram; a IA investiga e propêÂµe | (no Telegram) | ê°Å¸Â§Â ê°Å¸Â¤â |
| 10 | Dizer "sim" (ou "nêÂ£o"); o bot executa e anota | (no Telegram) | ê°Å¸Â§Â ê¢Å¡â¢ê¯Â¸Â |

## A prova

- `testar_travas.py` na VPS de teste (Ubuntu 24.04): **52 PASSOU, TUDO OK** ê¢â¬â lista vazia recusa, leitura responde, `.env` e isca fora da êÂ¡rea nêÂ£o saem (nem pelo `du --files0-from`, nem por link simbêÂ³lico), a IA nêÂ£o apaga nem com ordem direta, 18 comandos/opêÂ§êÂµes perigosos recusados, 20 confirmaêÂ§êÂµes conferidas (inclusive "sêÂ­" e "no" no meio da frase, como em "o que estêÂ¡ no log"), fluxo pedido ê¢â â proposta ê¢â â sim ê¢â â apagado.
- `instalar.sh` testado de ponta a ponta numa pasta nova da VPS, com o Telegram falso: suêÂ­te da êÂ©poca (45) passando, serviêÂ§o no ar, `/start` de estranho recusado e anotado, `--dono` gravado, pergunta respondida ("Tem 131 GB livres de 193 GB"), reinstalaêÂ§êÂ£o mantendo o `.env`.
- Os furos achados por revisores independentes e corrigidos estêÂ£o em [FALHAS.md](FALHAS.md).


---

Feito pelo [INEMA.CLUB](https://inema.club) ê¢â¬â grêÂ¡tis, direto na internet.

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>