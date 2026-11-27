# Extrator de comentários do YouTube

Ferramenta gratuita e de código aberto para **extrair, filtrar, analisar e exportar comentários de vídeos do YouTube** para pesquisa e estudo.

É um único arquivo HTML: roda direto no navegador, sem instalar nada e sem servidor. Os dados vão do YouTube direto para o seu computador.

## O que ela faz

- **Extrai** todos os comentários e respostas de um ou mais vídeos, pela API oficial do YouTube (YouTube Data API v3).
- **Filtra** por palavra, autor, vídeo, tipo (comentário ou resposta), número mínimo de curtidas e perguntas.
- **Analisa**:
  - comentários por dia e horário de publicação;
  - palavras e expressões mais frequentes;
  - autores mais ativos;
  - comentários mais curtidos;
  - tom aproximado (positivo, neutro, negativo).
- **Exporta** em CSV (abre no Excel e no Google Sheets), JSON ou TXT só com os textos.

## Como usar

### Opção 1: online

Acesse a versão publicada no GitHub Pages:
`https://fabiobispodossantos.github.io/extrator-comentarios-youtube/`

### Opção 2: no seu computador

1. Baixe o arquivo [`index.html`](index.html) (ou clique em **Code → Download ZIP**).
2. Abra o arquivo com dois cliques. Ele abre no Chrome, Edge ou Firefox.

### Passos dentro da ferramenta

1. Cole sua **chave da API do YouTube** (veja abaixo como conseguir).
2. Cole o link de um ou mais vídeos, um por linha. Funciona com `youtube.com/watch?v=`, `youtu.be/`, Shorts e lives.
3. Clique em **Extrair comentários**.
4. Use as abas **Comentários**, **Análise** e **Exportar**.

## Como conseguir uma chave da API (grátis)

1. Acesse o [Google Cloud Console](https://console.cloud.google.com/) e crie um projeto.
2. Em **APIs e serviços → Biblioteca**, ative a **YouTube Data API v3**.
3. Em **APIs e serviços → Credenciais → Criar credenciais → Chave de API**, gere a chave.
4. Recomendado: edite a chave e restrinja o uso só à YouTube Data API v3.

A cota gratuita é de 10.000 unidades por dia. Cada página de até 100 comentários custa 1 unidade, então dá para extrair centenas de milhares de comentários por dia sem custo.

## Privacidade e segurança

- **Sua chave fica no seu navegador.** Ela só é enviada para `googleapis.com`. A opção "Lembrar a chave" guarda a chave no armazenamento local do seu navegador. Desmarque essa opção em computadores compartilhados.
- **Nunca publique sua chave** em repositórios, prints ou mensagens.
- A ferramenta não tem servidor próprio, rastreamento nem coleta de dados.

## Uso ético dos dados

Comentários contêm nomes de usuário e opiniões de pessoas reais. Em pesquisas:

- Respeite a LGPD (Lei nº 13.709/2018) e os [Termos de Serviço da API do YouTube](https://developers.google.com/youtube/terms/api-services-terms-of-service).
- Anonimize autores ao publicar resultados.
- Use os dados apenas para a finalidade da pesquisa e não exponha pessoas individualmente.
- Se a pesquisa for acadêmica com seres humanos, verifique se ela precisa passar por um comitê de ética.

## Colunas exportadas

| Coluna | Descrição |
| --- | --- |
| `videoId`, `videoTitle` | Vídeo de origem |
| `type` | `comentário` ou `resposta` |
| `id`, `parentId` | Identificador do item e do comentário ao qual responde |
| `author`, `authorChannel` | Autor e link do canal |
| `text` | Texto original |
| `likes`, `replyCount` | Curtidas e número de respostas |
| `published`, `updated` | Datas de publicação e de edição (UTC) |
| `link` | Link direto para o comentário |

## Limitações

- A API não retorna comentários ocultos, em revisão ou removidos, então o total pode ser menor que o contador do YouTube.
- A análise de tom usa um dicionário simples de palavras em português e inglês. Ela é indicativa, não substitui análise qualitativa.
- Vídeos com comentários desativados não podem ser extraídos.

## Contribuindo

Sugestões e correções são bem-vindas: abra uma *issue* ou envie um *pull request*. Por ser um único arquivo HTML, basta editar o `index.html` e testar no navegador.

## Licença

Distribuído sob a [licença MIT](LICENSE): você pode usar, copiar, modificar e redistribuir livremente, inclusive para fins comerciais, mantendo o aviso de copyright.
