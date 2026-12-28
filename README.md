# TzPlay

Player de IPTV para Samsung Smart TV com Tizen 6.0 ou superior.

O TzPlay abre a lista que você já usa, em Xtream Codes ou M3U. Canais, filmes e séries vêm dessa lista. O aplicativo não vende nem inclui conteúdo.

Download e uso são gratuitos. Não há teste, ativação nem mensalidade.

![Tela inicial do TzPlay com o catálogo de demonstração](screenshots/inicio.png)

As imagens deste README foram capturadas com o catálogo de demonstração. Títulos, pôsteres e canais são fictícios.

## Destaques

- Interface de TV, pensada para o controle remoto
- Ao vivo com categorias, programa atual e o que vem a seguir
- Guia de programação com a linha do horário atual
- Filmes e séries em fileiras, com ficha, elenco, temporadas e episódios
- Continuar de onde parou
- Minha lista e perfis separados
- Busca de canais, filmes e séries, sem diferenciar acento
- Player com áudio, legendas, Picture in Picture e diagnóstico
- TMDB opcional, com a chave da sua própria conta
- Parental com PIN

## Telas

### Entrada

Entre com servidor, usuário e senha do painel Xtream, ou com o endereço da lista M3U.

![Tela de login](screenshots/login.png)

### Perfis

Cada perfil guarda a própria lista e o próprio progresso.

![Seleção de perfil](screenshots/perfis.png)

### Ao vivo

A lista mostra o canal, o programa atual e o painel da direita traz o agora e o a seguir.

![TV ao vivo](screenshots/ao-vivo.png)

### Guia

A grade cobre duas horas e meia. A linha vertical marca o horário atual.

![Guia de programação](screenshots/guia.png)

### Filmes

O destaque acompanha o título em foco. A fileira mostra os lançamentos da lista.

![Catálogo de filmes](screenshots/filmes.png)

Na ficha entram sinopse, elenco, trailer e, com o TMDB ligado, nota e dados extras.

![Ficha de um filme](screenshots/filme.png)

### Séries

Temporadas ficam em abas. Os episódios seguem em fileira.

![Catálogo de séries](screenshots/series.png)

![Ficha de uma série](screenshots/serie.png)

### Busca

Um único campo encontra canal, filme e série.

![Busca no catálogo](screenshots/busca.png)

### Player

No ao vivo, o player mostra o programa atual, o próximo e os controles de faixa, Picture in Picture e diagnóstico.

![Player ao vivo](screenshots/player.png)

### Minha lista

Canais, filmes e séries ficam juntos, com lembretes e o que já foi visto.

![Minha lista](screenshots/lista.png)

## Instalação

A TV Samsung não instala o arquivo sozinha. É preciso o modo desenvolvedor e o [Apps2Samsung](https://apps2samsung.com/).

1. Na TV, abra **Apps**, digite `12345` e ligue o modo desenvolvedor. Informe o IP do celular ou do computador.
2. No celular ou no PC, abra o Apps2Samsung.
3. Em **Settings > Installing > Your sources**, adicione:
   `https://github.com/michaellrz/TzPlay-app`
4. Instale o TzPlay.

Sem o modo desenvolvedor, a TV recusa o aplicativo.

A versão atual está nas [Releases](https://github.com/michaellrz/TzPlay-app/releases). Página de instalação: [https://michaellrz.github.io/TzPlay-app/](https://michaellrz.github.io/TzPlay-app/).

O autor autoriza o Apps2Samsung e o TV-Store a redistribuir o `.wgt` publicado neste repositório. O código-fonte não é aberto.

## Atualização

Quando sair uma versão nova, ela entra numa Release deste repositório. O Apps2Samsung encontra a versão sozinho. A TV não atualiza sozinha: abra o Apps2Samsung e instale a atualização.

## Doação

O TzPlay continua gratuito se ninguém doar. A doação é só um apoio.

Pix: [https://nubank.com.br/cobrar/5tz55/6b3298c5-738f-4620-abcc-988b77f6e699](https://nubank.com.br/cobrar/5tz55/6b3298c5-738f-4620-abcc-988b77f6e699)

Se quiser avisar, escreva para [tzplayapp@gmail.com](mailto:tzplayapp@gmail.com).

## Privacidade e termos

- [Termos de Uso e Política de Privacidade](https://michaellrz.github.io/TzPlay-app/legal.html)
- Suporte: [tzplayapp@gmail.com](mailto:tzplayapp@gmail.com)
- Desenvolvedor: michaellrz

Este produto usa a API do TMDB, mas não é endossado nem certificado pelo TMDB.
