# VidroPronto Site - Deploy

## Rodar localmente

```bash
npm install
npm run dev
```

## Build

```bash
npm run build
```

## Deploy recomendado

1. Crie um repositório no GitHub: `vidropronto-site`.
2. Envie todos os arquivos deste pacote para o repositório.
3. Entre na Vercel.
4. New Project > Import Git Repository > selecione `vidropronto-site`.
5. Framework: Vite.
6. Build Command: `npm run build`.
7. Output Directory: `dist`.
8. Deploy.
9. Em Settings > Domains, adicione `vidropronto.com.br` e `www.vidropronto.com.br`.
10. Ajuste os registros DNS exatamente como a Vercel mostrar.

## WhatsApp configurado

Número: +55 67 9305-2233
Link usado: https://wa.me/556793052233

## Arquivos importantes

- `src/main.jsx`: conteúdo do site.
- `src/styles.css`: visual, responsividade e animações.
- `public/logo-vidropronto.png`: logo.
- `vercel.json`: headers de segurança.
