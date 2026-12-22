# OneTap — Landing Page de Produção

Pasta pronta para publicação direta no **GitHub + Vercel** (sem precisar de build ou Node.js).

## Arquivos incluídos
- `index.html` — Landing page completa (padrão Dark Mode preto fosco + dourado, motor WebGL unificado, 3 modelos oficiais: Google Avaliações, WhatsApp e Instagram, modal com contadores e desconto progressivo).
- `og-image.png` — Miniatura de compartilhamento `1200×630` para WhatsApp, Instagram e redes sociais.
- `favicon.svg`, `favicon-32x32.png`, `apple-touch-icon.png` — Ícones oficiais da aba e tela inicial.

## Como publicar em 5 minutos (GitHub + Vercel)
1. Crie um repositório no GitHub (ex.: `onetap-site`).
2. Envie os 5 arquivos desta pasta para a raiz do repositório.
3. Acesse `vercel.com`, clique em **Continue with GitHub**, selecione `onetap-site` e clique em **Deploy**.
4. Quando registrar seu domínio `.com.br` no Registro.br:
   - Conecte o domínio em **Settings → Domains** na Vercel.
   - No `index.html`, substitua `https://onetap-nfc.vercel.app` pelo seu domínio `.com.br` (linhas 23, 29 e 38).
