# Portal de clipping
Publicação via GitHub Pages a partir de main /docs. URL prevista: /alerta_inflacao/clipping/.
O índice indice.json contém {"editions":["AAAA-MM-DD"]}, sem duplicatas.
Cada edição usa edicoes/AAAA-MM-DD/{dados.json,clipping.txt,relatorio.md}.
dados.json: date, status, updated_at (ISO 8601), summary, articles (lista de source,published,title,summary,analysis,url).
Publique somente dados públicos e autorizados, verificados, com status explícito de revisão. Nunca inclua conteúdo restrito ou texto integral de artigos.
Grave os três arquivos antes de atualizar o índice. Em reprocessamento, confira os arquivos existentes e não sobrescreva edição revisada sem autorização. Use commit atômico quando possível. Confira os arquivos após escrita. Se falhar, entregue os produtos no ChatGPT e informe a falha; não declare publicação concluída.
A pasta homologacao contém dados sintéticos não indexados. Para teste local, copie seus três arquivos para edicoes/2026-12-01 e acrescente a data ao índice em uma cópia de trabalho; não publique a fixture como edição real.
