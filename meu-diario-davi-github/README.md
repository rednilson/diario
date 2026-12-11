# Meu Diário — versão para celular (GitHub Pages)

Diário diário para crianças, em um único arquivo `index.html`, sem
precisar de aplicativo instalado nem de conta em nenhum serviço.

**Abas:** Hoje • Calendário • Agenda • Sonhos e Desejos • Meu Livro • Perfil

- **Hoje:** frase motivacional do dia, humor com emoji, texto do
  diário que salva sozinho e foto do dia pela câmera ou galeria.
- **Calendário:** o mês com o emoji de humor de cada dia.
- **Agenda:** catequese, coroinha, natação, futebol, inglês, escola,
  tarefas de casa, aniversários e outros, com repetição, horário,
  aviso e marcar como feito.
- **Sonhos e Desejos:** livro que quer ler, filme que quer assistir,
  passeio, profissão, objetivo na escola, no esporte, com amigos e
  outro. Cada sonho tem o campo “o que estou fazendo para atingir
  esse objetivo”, status (Sonhando / Tentando / Consegui) e barra
  de progresso. Dá para incluir novos sonhos sem limite.
- **Meu Livro:** escolhe o período e o formato — PDF ou HTML —,
  vê a prévia em páginas A4 para aprovar e só então baixa.
  Vários dias por página, sem cortar um dia no meio.
- **Perfil:** nome, idade, foto ou emoji de avatar e cor favorita,
  que muda a cor do app. Serve para qualquer criança usar.
- **Backup:** exporta tudo em um arquivo `.json` (dias, fotos,
  compromissos, sonhos e perfil) para enviar por e-mail e restaurar
  em outro celular.

## Privacidade — leia antes de publicar

Os textos, fotos e compromissos **não vão para o GitHub nem para
nenhum servidor**. Eles ficam guardados só no navegador do aparelho
que está usando (`localStorage`).

O que vai para o GitHub é só o código do app. Se o repositório for
público, qualquer pessoa com o link consegue abrir o app vazio,
mas **não vê o diário do Davi**, porque o diário está no celular
dele, não no site. Mesmo assim, o diário abre com PIN de 4 números.

## Estrutura do projeto

```
meu-diario-davi/
├── index.html          # o app inteiro (HTML + CSS + JavaScript)
├── manifest.json       # nome, cores e ícones para “Adicionar à tela inicial”
├── sw.js               # service worker: deixa o app abrir offline
├── icons/
│   ├── icon-192.png
│   ├── icon-512.png
│   ├── apple-touch-icon.png
│   ├── favicon-32.png
│   └── favicon.svg
├── .nojekyll           # diz ao GitHub Pages para servir os arquivos como estão
└── README.md           # este arquivo
```

O app precisa de internet na primeira abertura para carregar as
fontes e as bibliotecas de PDF (Google Fonts e cdnjs). Depois disso,
o `sw.js` guarda o app no aparelho e ele abre offline. A geração
do PDF usa essas bibliotecas da internet; sem internet, use o
formato HTML, que tem as mesmas páginas.

## Como colocar no ar (GitHub Pages)

### Opção A — pelo site do GitHub (sem instalar nada)

1. No GitHub, crie um repositório novo, por exemplo
   `meu-diario-davi`. Pode ser público (o Pages gratuito funciona
   com repositório público).
2. Clique em **Add file → Upload files** e envie **todos** os
   arquivos desta pasta, mantendo a pasta `icons/` como está.
   Confirme com **Commit changes**.
3. Vá em **Settings → Pages**.
4. Em **Build and deployment → Source**, escolha
   **Deploy from a branch**.
5. Em **Branch**, escolha **main** e a pasta **/ (root)**.
   Salve.
6. Aguarde 1 a 2 minutos e recarregue a página do Pages.
   O endereço vai ser parecido com:
   `https://SEU-USUARIO.github.io/meu-diario-davi/`

### Opção B — pelo terminal (git)

```bash
git init
git add .
git commit -m "Meu Diário - primeira versão"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/meu-diario-davi.git
git push -u origin main
```

Depois ative o Pages como no passo 3 a 6 da Opção A.

## Como usar no celular

1. Abra o endereço do Pages no navegador do celular.
2. Na primeira vez, o Davi cria o PIN dele, de 4 números.
3. **Pais — façam isto na primeira configuração:** na aba
   **Perfil**, no cartão **“Acesso dos pais (recuperação)”**,
   definam o PIN de recuperação, de 4 números. Ele abre o diário
   mesmo se a criança trocar o PIN dela. Esse PIN fica guardado
   só naquele aparelho, como hash, e **não está escrito em
   nenhum arquivo do projeto** — por segurança, não coloque o
   número dele neste repositório.
4. Para colocar o ícone na tela inicial:
   - **Android (Chrome):** menu ⋮ → **Adicionar à tela inicial**
     (ou **Instalar app**, se aparecer).
   - **iPhone (Safari):** botão Compartilhar → **Adicionar à
     Tela de Início**.
5. Para trocar de aparelho: na aba do livro/backup, toque em
   **Exportar backup**, envie o arquivo `.json` por e-mail para
   você mesmo, abra o app no celular novo e toque em
   **Restaurar backup**.

## Avisos de compromissos

Os avisos funcionam com o app aberto, como a tela de Avisos do
app explica. Não há alerta com o app fechado neste formato de
aplicação web.

## Atualizar o app depois

Substitua os arquivos no repositório (um novo `commit`) e o
GitHub Pages publica a nova versão sozinho em 1 a 2 minutos.
O diário que já está no celular não se apaga com a atualização,
porque ele fica no navegador do aparelho — mas faça um backup
antes, por segurança.
