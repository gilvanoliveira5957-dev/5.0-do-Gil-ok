
# Pagode do Gil 5.0 — app limpo (Guest + Admin) com backend

Este pacote contém dois sites separados:

- `guest.html` → **apenas formulário** (Convidado). Não mostra dados internos. **Não abre WhatsApp**. Envia para o backend.
- `admin.html` → **painel do administrador**: lista de convidados, totais e consumo/compras. Possui **sincronização manual** e **auto-sincronização (20s)**.
- `config.js` → onde você cola a **URL /exec** do Google Apps Script.
- `style.css`, `guest.js`, `admin.js`.

## Como publicar (GitHub Pages)
1. Crie um repositório público (ex.: `pagode-5-0-limpo`).
2. Envie os arquivos: `admin.html`, `guest.html`, `config.js`, `style.css`, `guest.js`, `admin.js`.
3. Em **Settings → Pages**: *Deploy from a branch* → `main` → `/ (root)`.
4. Aguarde 1–2 min.

### Seus links (troque pelo seu usuário/repo)
- Admin: `https://SEU-USUARIO.github.io/SEU-REPO/admin.html`
- Convidado: `https://SEU-USUARIO.github.io/SEU-REPO/guest.html`

## Como criar o backend (Google Apps Script + Planilha)
1. No Google Drive, crie uma **Planilha** (ex.: *RSVP Pagode do Gil*).
2. Na planilha: **Extensões → Apps Script**. Apague o código e cole:

```javascript
const SHEET_NAME = 'RSVP';
function getSheet_() {
  const ss = SpreadsheetApp.getActive();
  let sh = ss.getSheetByName(SHEET_NAME);
  if (!sh) sh = ss.insertSheet(SHEET_NAME);
  if (sh.getLastRow() === 0) { sh.appendRow(['ts','nome','grupo','qtd','status','notas']); }
  return sh;
}
function doPost(e) {
  try {
    const data = JSON.parse(e.postData.contents);
    getSheet_().appendRow([data.ts||Date.now(), data.nome||'', data.grupo||'', Number(data.qtd)||1, data.status||'', data.notas||'']);
    return ContentService.createTextOutput(JSON.stringify({ok:true})).setMimeType(ContentService.MimeType.JSON);
  } catch(err) {
    return ContentService.createTextOutput(JSON.stringify({ok:false,error:String(err)})).setMimeType(ContentService.MimeType.JSON);
  }
}
function doGet(e) {
  const sh = getSheet_();
  const p = e.parameter||{};
  if (p.mode==='list') {
    const values = sh.getDataRange().getValues(); const head = values.shift();
    const idx = {}; head.forEach((h,i)=>idx[h]=i);
    const out = values.map(r=>({ ts:String(r[idx.ts||0]), nome:r[idx.nome||1], grupo:r[idx.grupo||2], qtd:r[idx.qtd||3], status:r[idx.status||4], notas:r[idx.notas||5] }));
    return ContentService.createTextOutput(JSON.stringify(out)).setMimeType(ContentService.MimeType.JSON);
  }
  return ContentService.createTextOutput('OK');
}
```

3. **Implantar → Nova implantação → Aplicativo da web**  
   - Executar como: **Você**  
   - Acesso: **Qualquer pessoa**  
   - Implantar → autorize → copie a **URL /exec**

4. No repositório, edite **`config.js`** e cole sua **URL /exec** em `BACKEND_URL`.

Pronto! O formulário grava no Google Sheets e o Admin mostra tudo.
