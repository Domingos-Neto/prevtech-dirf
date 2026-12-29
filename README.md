# PrevTech — Portal do Informe de Rendimentos (cliente PWA)

Entrega online do comprovante de rendimentos para servidores ativos,
aposentados e pensionistas do RPPS (antigo Emissão de DIRF). O sistema
não gera declaração nem calcula valores: disponibiliza o PDF do informe
já gerado pelo instituto, com consulta por CPF + data de nascimento.
A URL, o repositório e o prefixo do código de licença (DIRF-) não mudam.

Site estático autocontido (sem CDN e sem dependências): `index.html`,
`manifest.webmanifest`, `sw.js` e ícones. Fala com o servidor de licenças
em `https://prevtech-license-server.onrender.com`.

- **Portal do servidor:** `?instituto=<slug>` (ou `#/portal/<slug>`) —
  consulta só com CPF + data de nascimento e baixa o informe de rendimentos em PDF.
- **Área do instituto:** `#/instituto` — ativação com o código
  `DIRF-XXXX-XXXX-XXXX`, configuração do portal, importação da planilha
  `dados.xlsx` (ou .csv) + PDFs (ZIP, vários arquivos ou pasta) e lista
  de documentos em ordem alfabética pelo nome do segurado, com busca por
  nome/código/número e paginação de 20 por página (bases de 1.200+),
  botões **Ver PDF**, **Substituir PDF** e **Excluir** por documento e
  faixa de licença no topo do painel (nome do instituto + validade e
  dias que faltam; âmbar a ≤30 dias, vermelha a ≤7/vencida). A leitura
  do .xlsx e do ZIP é feita no navegador, sem biblioteca externa; o
  envio vai em lotes de até 200 documentos. O nome do segurado (coluna
  opcional NOME ou derivado do NOME_ARQUIVO) fica guardado e aparece só
  na área do instituto; CPF e nascimento nunca são gravados (só HMAC) e
  o nome nunca aparece no portal público. Documentos importados antes
  de 29/12/2026 aparecem sem nome até a reimportação.
- **Botões flutuantes "Como usar" + "Informações":** só nas telas de
  login/consulta (inicial, portal do segurado e ativação do instituto),
  nunca no painel logado; o "Informações" explica o fim da DIRF
  (substituída pelo eSocial e pela EFD-Reinf para fatos geradores a partir
  de 01/01/2025 — IN RFB nº 2.043/2021, art. 3º, § 1º, com redação da
  IN RFB nº 2.181/2024), a continuidade do comprovante de rendimentos da
  pessoa física (IN RFB nº 2.060/2021, entrega até 26/02/2027 referente ao
  ano-calendário 2026), como baixar com CPF + data de nascimento e que o
  código do instituto continua começando com DIRF-.

## Como publicar no GitHub Pages

1. Criar um repositório **público** novo (sugestão: `prevtech-dirf`),
   sem README inicial, e liberar o acesso do Muse a ele
   (Only select repositories, mantendo os demais marcados).
2. Subir estes arquivos na branch `main`:
   `index.html`, `manifest.webmanifest`, `sw.js` e `icon.svg`
   (e este README, opcional).
3. No repositório: **Settings → Pages → Build and deployment →
   Deploy from a branch → `main` / `(root)` → Save**.
4. Em 1–2 minutos o sistema fica em
   `https://domingos-neto.github.io/prevtech-dirf/`.

Nenhum dado real fica neste repositório: os PDFs e a relação
CPF + nascimento ficam só no servidor (banco privado), nunca na página.

## Como o instituto usa

1. Abrir `https://domingos-neto.github.io/prevtech-dirf/#/instituto`
   e ativar com o código recebido na compra — ele continua começando com DIRF- (vale para até
   2 aparelhos, conforme a licença).
2. Preencher nome do instituto, endereço do portal (slug), ano do informe,
   marcar **Portal publicado** e salvar.
3. Em **Importar documentos**, selecionar a planilha `dados.xlsx`
   (colunas CPF, DATA_NASCIMENTO, NOME_ARQUIVO e NOME opcional) e os PDFs — ZIP,
   vários arquivos ou a pasta `originais`/`documentos` — e importar.
   Conferir o relatório (importados, linhas sem PDF, PDFs sem linha).
4. Copiar o **link de consulta** e divulgar aos servidores (site,
   WhatsApp, mural com QR Code). O servidor informa só CPF e data de
   nascimento e baixa o informe de rendimentos.
5. Na lista de documentos, buscar pelo nome do segurado e usar
   **Ver PDF**/**Substituir PDF** para conferir ou trocar o informe de
   uma pessoa sem reimportar a base.
6. Para pausar as consultas, desmarcar **Portal publicado** e salvar.
   Se a licença vencer ou for bloqueada, o portal fecha sozinho.
