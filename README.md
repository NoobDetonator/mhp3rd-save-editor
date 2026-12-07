# MHP3rd Save Editor

Editor de save do **Monster Hunter Portable 3rd** (ULJM05800). É um arquivo só: abre no navegador, sem instalar nada e sem internet.

*[English below](#english)*

![Tela do editor](tela.png)

## Como usar

1. Baixe o **MHP3rd-Save-Editor.html** na [página de downloads](../../releases/latest).
2. Dê dois cliques nele. Ele abre no navegador (testado no Chrome e no Edge).
3. Arraste a pasta `ULJM05800` do seu save para a página. Também aceita o `.zip` dela.
4. Edite e clique em **Baixar save (.zip)**.
5. Extraia o `.zip` em `PSP/SAVEDATA`, trocando a pasta antiga.

> **Faça uma cópia do seu save antes.** Use por sua conta e risco.

**Onde fica o save**

| Onde você joga | Pasta |
|---|---|
| PPSSPP | `memstick/PSP/SAVEDATA/ULJM05800` |
| Yakumo (Windows) | `%APPDATA%\Yakumo\MHP3rd\ms0\PSP\SAVEDATA\ULJM05800` |

## O que dá para editar

- **Caçador:** nome, sexo, dinheiro e Pontos Yukumo
- **Itens:** bolsa e caixa, separados por tipo e por monstro, com adição em massa e botão para esvaziar tudo (ou só um tipo)
- **Equipamentos:** por tipo, um a um ou todos de uma vez
- **Amuletos:** raridade, skills, pontos e slots
- **Quests da vila:** concluir uma a uma ou até a estrela que quiser
- **Guild Hall e HR:** concluir até o HR que quiser (HR1 a HR6). O HR sobe junto, como no jogo, para as estrelas abrirem
- **Felynes:** nome, frase, nível e lealdade
- **Fazenda (experimental):** copiar os níveis de outro personagem do mesmo save

Não edita a aparência do personagem.

## Bom saber

- O save é lido e gravado só no seu computador. A página bloqueia qualquer conexão com a internet.
- O editor abre de novo o save que gerou e confere tudo antes de entregar o arquivo.
- Os nomes de itens e quests estão em inglês.
- O editor foi testado abrindo e gravando saves do PPSSPP e do Yakumo. As regras de quests e HR foram conferidas rodando o próprio código do jogo, mas quests, amuletos e fazenda ainda não foram testados jogando, nem em um PSP de verdade.
- No Guild Hall o HR só sobe. Se precisar voltar, use o botão Desfazer antes de baixar.
- Amuletos com pontos impossíveis contam como trapaça no online. Prefira valores normais.

## Créditos

- [MHEF](https://github.com/svanheulen/mhef), de Seth VanHeulen (GPL-3.0): criptografia do save
- [PPSSPP](https://github.com/hrydgard/ppsspp) (GPL-2.0 ou posterior): criptografia do PSP e assinatura do PARAM.SFO
- [MHP3-ASS](https://github.com/AthenaADP/MHP3-ASS), de Athena (MIT): skills dos amuletos
- [MHP3rd-Saveditor](https://github.com/Algorytmo/MHP3rd-Saveditor), de Algorytmo: posições dos itens e nomes
- [CWCheat Database Plus](https://github.com/Saramagrean/CWCheat-Database-Plus-), de Saramagrean: posições de alguns campos

Feito com ajuda do Claude. Licença [GPL-3.0](LICENSE).

Projeto de fã, sem ligação com a Capcom. Monster Hunter é marca da Capcom. Nenhum arquivo do jogo está incluído.

## English

Single-file save editor for **Monster Hunter Portable 3rd** (ULJM05800). No install, works offline. The interface is in Portuguese; item and quest names are in English.

1. Download **MHP3rd-Save-Editor.html** from the [latest release](../../releases/latest) and open it in your browser.
2. Drop your `ULJM05800` save folder (or its `.zip`) on the page.
3. Edit, then click **Baixar save (.zip)** and extract it into `PSP/SAVEDATA`.

**Back up your save first.** Everything runs on your computer: the page blocks all network access.
