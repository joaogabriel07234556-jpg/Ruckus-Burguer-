# Ruckus Burguer & BBQ — Site Oficial

Site estático profissional e responsivo da **Ruckus Burguer & BBQ** (Alfenas-MG), com cardápio digital interativo, carrinho no navegador e envio organizado de pedidos para o WhatsApp `(35) 91017-8854`.

## Executar localmente

```bash
npm install
npm run dev
```

Para gerar a versão final estática na pasta `dist/`:

```bash
npm run build
```

## Publicar grátis no GitHub Pages

O repositório já possui o fluxo automático configurado em `.github/workflows/deploy.yml` e compatibilidade de caminhos para subpastas (`https://seu-usuario.github.io/nome-do-repositorio/`):

1. Envie todos os arquivos deste projeto para um repositório no GitHub (branch `main` ou `master`).
2. No repositório do GitHub, acesse **Settings → Pages**.
3. Em **Build and deployment → Source**, selecione **GitHub Actions**.
4. Aguarde o workflow **Deploy para GitHub Pages** concluir (cerca de 1 minuto) e acesse o link gerado.

## Publicar grátis no Cloudflare Pages

- **Build command:** `npm run build`
- **Build output directory:** `dist`

## Como editar cardápio, preços e informações

- **Dados da empresa, WhatsApp, unidades e redes sociais:** `src/data/business.ts`
- **Categorias, produtos demonstrativos, preços e adicionais:** `src/data/menu.ts`
