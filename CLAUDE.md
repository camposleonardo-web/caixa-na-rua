# Caixa na rua (Toleguini Vendas) — notas do projeto

Marca: Toleguini. `logo.png` (logo da empresa) fica no topo do app; `icon-192.png` e `icon-512.png` são o ícone de vendas criado pelo dono.

App de caixa para vendedores de rua (Guilherme, irmão do dono do projeto, e Tony, o sogro). Eles têm pouca
habilidade com celular: tudo precisa ser simples, com botões grandes e textos em português.

## Como está feito

- Um único arquivo `index.html` (HTML, CSS e JS juntos, sem build e sem bibliotecas), mais
  `manifest.json`, `sw.js` e os ícones. É um PWA publicado pelo GitHub Pages da branch `main`:
  https://camposleonardo-web.github.io/caixa-na-rua/
- Cada push na `main` atualiza o site. Ao mudar arquivos guardados pelo `sw.js`, aumente a
  versão em `CACHE` (`caixa-rua-vN`) para os celulares pegarem a versão nova.
- Funciona sem internet e sem conta: os dados ficam no `localStorage` do celular
  (chave `caixa-rua-v1`, formato `ver:3`; a preferência de vendedor fica em `caixa-rua-pref`).
  Não use nuvem nem login: os vendedores não têm conta no Claude.

## Dados (`S`)

- `vend`: os dois vendedores, ids fixos `a` (Guilherme) e `b` (Tony); os nomes podem ser trocados.
- `m`: lançamentos `{id,v,d,tipo:'e'|'x',valor,cli,desc,cat,hora,u}`. `u` é a hora da última
  alteração; apagar vira lápide `{id,v,d,del:1,u}`. `r:1` marca o que veio de outro celular.
  `demo:1` marca os dados de exemplo (nunca são enviados).
- `cli`: clientes `{id,nome,tel,obs,u}`; nas vendas o cliente é guardado pelo nome.
- `ini[v][dia]`: dinheiro do começo do dia `{valor,u}`.
- `sent`: hora do último envio. Só é enviado o que foi alterado neste celular depois disso.

## Troca entre celulares (WhatsApp)

- "Atualizar → Enviar" junta o que mudou, comprime (gzip + base64url) e manda um link
  `…/index.html#rx=<código>` pelo WhatsApp. Fora do link, o código aparece como `CX1.<código>`.
- Quem recebe toca no link ou cola a mensagem. A junção usa o `id` e fica com o `u` mais novo.
- Clientes com o mesmo nome e ids diferentes são juntados pelo nome.

## Abas

Caixa (dia a dia, por vendedor ou "Juntos"), Clientes (cadastro com telefone e WhatsApp),
Relatório (resumo, gráficos, quem mais comprou, produtos, dia da semana, fiado, clientes sumidos)
e Atualizar (enviar e receber, cópia de segurança, quem usa este celular).

## Voz e foto

- "Falar venda" usa o reconhecimento de voz do navegador (Chrome no Android) e um leitor local
  de frases (`localParse`), por exemplo "vendi 3 dúzias pra Dona Maria, 45 reais no Pix".
  Sempre passa pela tela de conferência antes de lançar.
- Dentro do Claude (artefato), `window.claude` existe e a página usa o Claude para ler a fala
  e a foto do papel. Fora do Claude, o botão de foto fica escondido.

## Simulador

Existe uma cópia do app como artefato no Claude:
https://claude.ai/artifact/WvfQQmB1kVFYAuUHa8W7Zc. Ao mudar o app, atualize também o artefato.
