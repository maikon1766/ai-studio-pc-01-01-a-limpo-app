> **01/01-A — 💰 Só o econômico, claro e arrumado no celular:**
> - **Para a IA vai SÓ o seu ⚙️ System prompt + a conversa** — agora isso está no próprio núcleo do app, não depende de módulo nenhum ligar. Nunca vai memória do cérebro, resumo automático, guia ou pacote escondido (mesmo que um backup antigo tente ligar). Código/arquivo grande de mensagens antigas vai encurtado; imagem só na última mensagem.
> - **Resumo automático desligado de vez** (era uma chamada paga escondida). O 📋 continua, só quando você tocar.
> - **Conversa por voz**: saíram as regras escondidas; vai só o seu System prompt (as instruções de "fazer coisas" só se você ligar essa opção).
> - **Tema claro fixo** (saiu o botão 🌓). Caixas de código, terminal e prévias também claros.
> - **Celular**: o nome da conversa numa linha só e os botões embaixo, sem nada cortado; letra maior na mensagem.
> - **Sem trava de rolagem**: saiu a regra que travava a rolagem em tudo (`*`).

# 🤖 AI Studio PC (.exe) — v23/11-A

> **28/12-A — 🧼 IA isolada (sem o lixo):** igual ao index. Nada é juntado escondido no pedido (pacotes, memória, resumos automáticos); vão as últimas mensagens inteiras e as antigas só em texto, com código grande encurtado; imagens só na última. Importar backup traz só as conversas (os ajustes só se você confirmar).

O AI Code Studio numa **janela própria do Windows**, mais leve que o Meu Chat (sem banco de dados, sem login):
bom para **testar o Ollama** e comparar com as outras IAs.

## O que tem
- **⏱ Desempenho**: cada resposta mostra o tempo e os **tokens por segundo**. O botão ⏱ compara as IAs pela média.
- **🦙 Ollama**: se a IA escolhida for o Ollama, o programa liga ele sozinho (escondido).
- **🟣 Monica**: escolha "Monica" na lista — ou cole a chave como OpenAI: se a OpenAI recusar, ele testa na Monica e troca sozinho.
- **🗣 Voz natural grátis**: Francisca, Francisco, Antônio ou Thalita (⏱ → Voz). Precisa de internet.
- **🔤 Foto em texto**: a foto vira texto em português e vai para a IA (automático no Ollama, que não enxerga imagem).
- **📦 ZIP grande** (até ~3 milhões de letras de código), arquivos até 50 MB, **acentos certos** (UTF-8, UTF-16, Windows-1252).
- **💾 Salva sozinho** a cada mudança (agora no IndexedDB, que cabe muito mais) — a hora aparece no topo.
- **⌨️ Terminal** do computador dentro do app, com "↩ Mandar para a IA".

## Como gerar o .exe (igual ao Meu Chat)
1. No Mini SK: abra este zip como projeto → 🐙 GitHub → criar repositório (**privado**) → enviar.
2. No GitHub: **Actions** → "Programa .exe para Windows" → **Run workflow**.
3. Quando ficar verde: **Releases** → baixe **AIStudio-Instalar.exe** (ou o "sem-instalar").

Porta **7740** (abre junto com o Mini SK 7680, o Laboratório 7690 e o Meu Chat 7730).

## Novo na v24/11-A
- **🧰 Ferramentas** (botão no topo): Imagem, Dividir/Juntar, Markdown, Leitor de backup e Chat rápido — dentro do AI Studio.
  - **➡ Mandar para o chat**: o resultado da ferramenta vai direto para a caixa de mensagem.
  - **✂️ Em partes**: texto grande vai em pedaços (a IA só diz "recebi" até a última parte). Tamanho em ⏱.
  - **📥 Última resposta**: traz a resposta da IA para dentro da ferramenta.
- **📂 Importar backup** (☰): agora aceita backup do **Meu Chat**, do **ChatGPT**, do **Chat rápido** e listas de mensagens — viram conversas iguais às daqui.
- **👁️ Prévia de TSX/JSX** (React).
- **🧩 Mini SK**: link fixo da versão PWA. Cole o link em ⏱ → "Link fixo do Mini SK".
- **💬 Chat rápido**: aceita chave do Gemini (AIza… ou AQ.…).
