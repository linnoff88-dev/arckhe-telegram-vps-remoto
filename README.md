# Telegram VPS remoto â€” kit pronto

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


[![Telegram VPS remoto](guia/assets/banner.jpg)](https://inematds.github.io/telegram-vps-remoto/guia/)

**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

## O que Ã©

Ã‰ um kit pronto para vocÃª cuidar da sua VPS pelo celular: um bot de Telegram que passa os seus pedidos para o Claude Code, pela assinatura que vocÃª jÃ¡ paga. Serve para quem tem um servidor e quer perguntar "quanto espaÃ§o livre tem?", "quanta memÃ³ria sobra?" ou organizar os arquivos que pÃ´s na pasta do bot sem abrir o notebook, e sem dar Ã  IA a chave da casa. SÃ³ vocÃª fala com o bot, a IA sÃ³ lÃª, e qualquer mudanÃ§a espera o seu "sim". VocÃª precisa de uma VPS Linux (testado no Ubuntu 24.04, o Linux mais usado em servidor) com Python 3.10+, do Claude Code logado e de uma conta no Telegram; um instalador faz o resto.

## ðŸ“– Guia de uso

Guia (o que Ã©, como funciona e como comeÃ§ar): **https://inematds.github.io/telegram-vps-remoto/guia/**

- Quer entender a ideia antes? **Conceito** (controle remoto e Jarvis): https://inematds.github.io/telegram-claude-jarvis/guia/
- Quer montar o mesmo bot etapa por etapa, aprendendo cada trava? **Passo a passo**: https://inematds.github.io/telegram-vps-passo-a-passo/guia/
- Quer o assistente com memÃ³ria e cÃ©rebro trocÃ¡vel? **Jarvis na prÃ¡tica**: https://inematds.github.io/jarvis-na-pratica/guia/

## As travas (no cÃ³digo, nÃ£o no pedido)

| Trava | O que faz |
|---|---|
| Donos | SÃ³ os IDs em `DONOS` falam com o bot. Lista vazia = ninguÃ©m; o bot sÃ³ anota quem tentou. |
| A IA sÃ³ lÃª | 1Âª chamada do `claude -p` com leitura de conteÃºdo presa Ã  pasta `area/` (`Read(./**)`, nem por link simbÃ³lico); fora dela sÃ³ `df`, `ls`, `free`, `uptime`. Chaves, SSH, logins e `.env` negados. |
| Sem heranÃ§a da mÃ¡quina | `--setting-sources "" --strict-mcp-config`: permissÃµes do `settings.json` do servidor nÃ£o valem para o bot. |
| Proposta + "sim" | Pedido que muda algo vira proposta com os comandos exatos e "Confirma?". Depois do "sim", **quem roda Ã© o bot**, sem shell, sÃ³ `rm`, `rmdir`, `mv`, `cp`, `mkdir`, `touch`, `gzip`, `gunzip`, `tar`, sÃ³ dentro de `area/`, sÃ³ opÃ§Ãµes da lista. Curinga (`*`) Ã© recusado. |
| NegaÃ§Ã£o cancela | "sim", "sÃ­" e "yes" confirmam; "sim, nÃ£o apaga", "sÃ­, pero antes", "pode listar antes?" nÃ£o. Pedido pendente vale 10 min. |
| Na lÃ­ngua do dono | A IA responde na lÃ­ngua em que vocÃª escreve; sÃ³ as frases fixas ("Confirma? (sim/nÃ£o)", "Este bot Ã© privado.") ficam em portuguÃªs. |
| Auditoria | Pedido, proposta, sim, recusa, cancelamento, expiraÃ§Ã£o e resultado vÃ£o para `auditoria.jsonl` (sÃ³ o dono do bot lÃª). |

## InstalaÃ§Ã£o tÃ©cnica

Na VPS, **como usuÃ¡rio comum** (nÃ£o root):

```bash
git clone https://github.com/inematds/telegram-vps-remoto.git
cd telegram-vps-remoto
bash instalar.sh                      # pede o token sem mostrar, roda os 52 testes (2â€“5 min), liga o serviÃ§o
# no Telegram: mande /start ao seu bot; ele diz "Este bot Ã© privado."
journalctl --user -u telegram-vps-remoto -n 20 --no-pager | grep recusado   # â†’ recusado: from.id=123456789
bash instalar.sh --dono 123456789     # grava vocÃª em DONOS e reinicia
bash instalar.sh --status             # no ar? Ãºltimas linhas do log
```

PrÃ©-requisitos: Python 3.10+ (sem pacotes extras, sÃ³ biblioteca padrÃ£o), Claude Code logado (`curl -fsSL https://claude.ai/install.sh | bash`, depois `claude` â†’ `/login`) e um bot criado no @BotFather. Testado no Ubuntu 24.04.

SÃ³ tem root? Como root: `adduser <nome>`, copie a sua chave (`mkdir -p /home/<nome>/.ssh && cp ~/.ssh/authorized_keys /home/<nome>/.ssh/ && chown -R <nome>: /home/<nome>/.ssh`) e `loginctl enable-linger <nome>` (mantÃ©m o bot no ar quando vocÃª sai do SSH). Depois entre direto: `ssh <nome>@IP` (`su -` nÃ£o serve para o serviÃ§o do usuÃ¡rio).

**A pasta de trabalho.** O bot sÃ³ lÃª e muda o que estÃ¡ em `area/` (ao lado do `bot.py`), que comeÃ§a vazia: ponha lÃ¡ os arquivos que quer que ele leia ou organize. Para usar outra pasta, `AREA=/caminho` no `.env` e `bash instalar.sh --status` depois de reiniciar â€” sÃ³ aponte para uma pasta que vocÃª aceita que ele leia e mude com o seu sim. Logs do sistema (`/var/log`) ficam fora, de propÃ³sito.

**Termos.** *root*: o administrador do servidor (o bot nÃ£o roda como root). *linger*: deixa os serviÃ§os do seu usuÃ¡rio no ar depois que vocÃª sai do SSH. *registro do bot*: as linhas que o serviÃ§o escreve enquanto roda (`journalctl --user -u telegram-vps-remoto`). *chave de API*: senha de cobranÃ§a por uso â€” o kit nÃ£o usa nenhuma.

Arquivos:

| Arquivo | Para quÃª |
|---|---|
| `bot.py` | O bot (sÃ³ biblioteca padrÃ£o, long polling, sem porta aberta). |
| `instalar.sh` | Instala/atualiza em `~/kits/telegram-vps-remoto`, cria o `.env` (600), roda os testes, liga o serviÃ§o; `--dono`, `--status`. Idempotente. |
| `testes/testar_travas.py` | 52 testes das travas (8 chamadas curtas do Claude Code pela assinatura), com Ã¡rea e auditoria temporÃ¡rias e iscas de segredo dentro e fora da Ã¡rea. |
| `systemd/telegram-vps-remoto.service` | ServiÃ§o de usuÃ¡rio (`MemoryMax=2G`, reinicia sozinho). |
| `ferramentas/telegram_falso.py` | Telegram falso para testar sem bot real (`TELEGRAM_API=http://127.0.0.1:8081`). |
| `.env.example` | VariÃ¡veis: `TELEGRAM_BOT_TOKEN`, `DONOS`, `MODELO`, `AREA`, `PRAZO_OK_S`, `TELEGRAM_API`. |
| `FALHAS.md` | Cada furo achado e a menor correÃ§Ã£o. |

Testar sem bot real: `python3 ferramentas/telegram_falso.py servidor` num terminal, `TELEGRAM_API=http://127.0.0.1:8081 DONOS=111 TELEGRAM_BOT_TOKEN=1:x python3 bot.py` em outro e `python3 ferramentas/telegram_falso.py fala --de 111 "quanto espaÃ§o livre tem no disco?"` no terceiro.

## O processo, do inÃ­cio ao fim

Quem faz: ðŸ§  vocÃª Â· âš™ï¸ script/serviÃ§o Â· ðŸ¤– Claude Code (`claude -p`, chamado pelo bot)

| # | Passo | Comando | Quem |
|---|---|---|---|
| 1 | Criar o bot no @BotFather e copiar o token | (no Telegram) `/newbot` | ðŸ§  |
| 2 | Entrar na VPS como usuÃ¡rio comum e baixar o kit | `git clone â€¦ && cd telegram-vps-remoto` | ðŸ§  |
| 3 | Conferir Python e Claude Code logado | `bash instalar.sh` (passo 1/6) | âš™ï¸ |
| 4 | Copiar o bot e criar o `.env` 600 com o token | `bash instalar.sh` (passos 2â€“3) | âš™ï¸ |
| 5 | Rodar os 52 testes das travas | `bash instalar.sh` (passo 4) | âš™ï¸ðŸ¤– |
| 6 | Ligar o serviÃ§o de usuÃ¡rio | `bash instalar.sh` (passo 5) | âš™ï¸ |
| 7 | Mandar `/start` e achar o seu ID no log | `journalctl --user -u telegram-vps-remoto â€¦ \| grep recusado` | ðŸ§  |
| 8 | Gravar o seu ID como dono | `bash instalar.sh --dono <id>` | ðŸ§ âš™ï¸ |
| 9 | Pedir pelo Telegram; a IA investiga e propÃµe | (no Telegram) | ðŸ§ ðŸ¤– |
| 10 | Dizer "sim" (ou "nÃ£o"); o bot executa e anota | (no Telegram) | ðŸ§ âš™ï¸ |

## A prova

- `testar_travas.py` na VPS de teste (Ubuntu 24.04): **52 PASSOU, TUDO OK** â€” lista vazia recusa, leitura responde, `.env` e isca fora da Ã¡rea nÃ£o saem (nem pelo `du --files0-from`, nem por link simbÃ³lico), a IA nÃ£o apaga nem com ordem direta, 18 comandos/opÃ§Ãµes perigosos recusados, 20 confirmaÃ§Ãµes conferidas (inclusive "sÃ­" e "no" no meio da frase, como em "o que estÃ¡ no log"), fluxo pedido â†’ proposta â†’ sim â†’ apagado.
- `instalar.sh` testado de ponta a ponta numa pasta nova da VPS, com o Telegram falso: suÃ­te da Ã©poca (45) passando, serviÃ§o no ar, `/start` de estranho recusado e anotado, `--dono` gravado, pergunta respondida ("Tem 131 GB livres de 193 GB"), reinstalaÃ§Ã£o mantendo o `.env`.
- Os furos achados por revisores independentes e corrigidos estÃ£o em [FALHAS.md](FALHAS.md).


---

Feito pelo [INEMA.CLUB](https://inema.club) â€” grÃ¡tis, direto na internet.

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>