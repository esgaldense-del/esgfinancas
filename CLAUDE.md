# EG - Pessoal (versão pessoal do sistema Finanças - EG Consultoria)

App web instalável (PWA), HTML/JS puro, sem build. Publicado pelo GitHub Pages
(branch `main`, raiz) em https://esgfinancas.elisangelagaldense.com.br (arquivo `CNAME`).
Login e dados no Firebase, plano Spark: Authentication e-mail/senha + Firestore,
projeto `esgfinancas-64502` (separado do sistema das alunas) (configuração em `config.js`, não apagar).

## Arquivos
- `index.html`: layout e CSS (verde #173f32, vinho #700C0C, creme #f6f3ef; Playfair Display + Manrope)
- `app.js`: toda a lógica e telas (Dashboard, Lançamentos, Planejamento, Resumo, Cartões, Metas, Diagnóstico, Ajustes)
- `nuvem.js`: login/cadastro e sincronização com o Firestore
- `sw.js`: service worker
- `manifest.webmanifest`, `icone-*.png`: instalação no celular
- `firestore.rules`: regras do banco (cada usuária só lê e grava os próprios dados)

## Modelo de dados (Firestore: `users/{uid}/docs/{chave}`, campo `j` = JSON)
- `cfg`: `{rule:{o,v,i}, cats:[{id,name,type:rec|inv|desp,items:[{id,name,custo:O|V,venc}]}], cards:[{id,name,venc,buys:[{id,desc,value,n,start:"YYYY-MM",skip:[]}]}], env:{income,follow,abs,list:[{id,name,g:o|v|i,pct,weekly}]}}`
- `p-AAAA`: planejamento `{rec:[{id,name,day,v[12]}], pag:[...]}`
- `m-AAAA-MM`: lançamentos `{e:[{id,item,val,day,note}]}`
- Compra no cartão: `n=1` única, `n>1` parcelada, `n=0` recorrente.
- "Colar do Claude": linhas `AAAA-MM-DD;valor;desp|rec|inv;item;observação`.

## Como publicar uma atualização
1. Alterar os arquivos e rodar `node --check app.js sw.js nuvem.js`.
2. **Sempre** subir a versão do cache em `sw.js` (`pessoal-vN` → `pessoal-vN+1`), senão o celular continua com a versão antiga.
3. Commit e push direto na `main`. O GitHub Pages publica em ~2 min; a usuária recarrega o app duas vezes.
4. Nunca mudar a estrutura dos dados salvos sem migração: há usuárias com dados reais.

## Caixa de entrada (lançamentos pelo chat)
- Lançamentos chegam pelo repo PRIVADO `esgaldense-del/esgfinancas-entrada` (veja o CLAUDE.md de lá).
  Nunca coloque lançamentos neste repositório público.
- O robô grava em `users/{uid}/inbox/{id}` (campo `linhas`, mesmo formato do "Colar do Claude").
- O app, a cada `sync()`, chama `caixa()`: usa `claudeParse`/`claudeApply` (ignora repetidos), apaga o doc da caixa e mostra um aviso.
- `firestore.rules` precisa da regra de `inbox` (leitura e exclusão pela dona; criação só pela chave de serviço).
