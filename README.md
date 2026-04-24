# Hellena Velame — Landing Page

Site institucional de Hellena Velame, assessora patrimonial imobiliária.

## Arquivos

- `index.html` — página completa, auto-contida (HTML + CSS + JS + imagens em base64). Basta abrir em qualquer navegador ou servir em qualquer host estático.
- `vercel.json` — configuração de deploy para a Vercel.

## Como publicar em www.helenateste.robertamorelati.com

### 1. Subir no GitHub

```bash
# no terminal, dentro da pasta do projeto
git init
git add .
git commit -m "initial"
git branch -M main
git remote add origin https://github.com/SEU_USUARIO/hellena-velame.git
git push -u origin main
```

Se preferir pelo site: crie um repositório novo em github.com/new, depois faça upload dos arquivos pela interface web (botão "uploading an existing file").

### 2. Conectar à Vercel

1. Entre em [vercel.com](https://vercel.com) e faça login com sua conta GitHub.
2. Clique em **Add New → Project**.
3. Selecione o repositório `hellena-velame`.
4. A Vercel detecta automaticamente que é um site estático. **Não precisa mudar nada**, só clicar em **Deploy**.
5. Em ~30 segundos, o site estará no ar em uma URL `*.vercel.app`.

### 3. Conectar o subdomínio personalizado

No painel da Vercel do projeto:

1. **Settings → Domains**
2. Digite: `helenateste.robertamorelati.com`
3. A Vercel vai mostrar o registro DNS que você precisa adicionar. Deve ser algo como:
   - **Tipo:** CNAME
   - **Nome:** `helenateste`
   - **Valor:** `cname.vercel-dns.com`

4. Entre no painel DNS de **robertamorelati.com** (no registrador do domínio: Registro.br, GoDaddy, Cloudflare etc.) e adicione esse registro CNAME.

5. Se quiser que `www.helenateste.robertamorelati.com` também funcione, adicione também em **Domains** na Vercel e siga o mesmo processo (CNAME com nome `www.helenateste`).

6. Propagação DNS leva de 5 minutos a algumas horas. Assim que propagar, a Vercel emite o certificado SSL automaticamente (HTTPS gratuito).

## Atualizações futuras

Qualquer push pra branch `main` do GitHub dispara um novo deploy automático na Vercel. Não precisa mexer em nada.

## Notas técnicas

- Fontes: Cormorant Garamond (serif) + Montserrat (sans)
- Paleta: Marinho (#0B1F3A) + Dourado (#C9A05C)
- Imagens embutidas via data URI — o arquivo tem ~4MB por isso. Para otimizar futuramente, mover imagens para `/img/` e referenciar por caminho.
- React + Babel standalone, sem build step necessário.

---

© 2026 Hellena Velame Assessoria Patrimonial.
