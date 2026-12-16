# MetaFlux

**Your Money. Your Goals. Your Progress.**
Aplicação web de finanças pessoais da **Casi Art Soluções** (Angola): registe rendimentos e despesas, veja o saldo e acompanhe a sua meta em Kwanzas.

## Funcionalidades
- Login local e modo "Começar sem conta"
- Dashboard com saldo, rendimentos, despesas, meta, gráfico dos últimos 6 meses e resumo mensal
- Páginas: Rendimentos, Despesas, Quanto Tenho, Minha Meta, Configurações e Sobre
- Tema claro/escuro e instalação em qualquer dispositivo (responsivo)
- Os dados ficam guardados no navegador de cada utilizador (localStorage)

## Estrutura
| Ficheiro | Função |
|---|---|
| `index.html` | A aplicação (HTML, CSS e JavaScript num só ficheiro) |
| `404.html` | Página de erro |
| `robots.txt`, `sitemap.xml` | SEO |
| `favicon.svg`, `og-image.jpg` | Ícone e imagem de partilha |
| `_headers`, `_redirects` | Cabeçalhos de segurança e redireccionamentos (só Netlify) |
| `.nojekyll` | Evita o processamento Jekyll no GitHub Pages |

## Publicar no GitHub
```bash
git init
git add .
git commit -m "MetaFlux v1.0.0"
git branch -M main
git remote add origin https://github.com/SEU-UTILIZADOR/metaflux.git
git push -u origin main
```
Ou, no site do GitHub: **Add file > Upload files** e arraste todos os ficheiros extraídos.

### GitHub Pages
**Settings > Pages > Build and deployment > Deploy from a branch > `main` / `/ (root)`**.
O site fica em `https://SEU-UTILIZADOR.github.io/metaflux/`.

### Netlify (recomendado)
**Add new site > Import an existing project > GitHub** e escolha o repositório. Sem comando de build; pasta de publicação: `/`.
O Netlify aplica o `_headers` (cabeçalhos de segurança) e o `_redirects`. O GitHub Pages ignora esses dois ficheiros.

## Configurar antes de publicar
1. **Domínio:** o endereço usado é `https://metaflux-ao.netlify.app`. Se for outro, substitua-o em `index.html`, `robots.txt`, `sitemap.xml` e `_redirects`:
   ```bash
   sed -i 's#https://metaflux-ao.netlify.app#https://O-SEU-ENDERECO#g' index.html robots.txt sitemap.xml _redirects
   ```
2. **Google Analytics:** em `index.html`, troque `G-XXXXXXXXXX` pelo seu ID de medição. Os cliques no WhatsApp ficam registados como `whatsapp_click`.
3. **Google Search Console:** cole a meta tag de verificação no `<head>` do `index.html` (local marcado) e envie o `sitemap.xml`.

## Contactos
Casi Art Soluções, *Seu Projecto, Nossa Execução*
WhatsApp: 928 379 657 · casiartsolucoes.ao@gmail.com

## Licença
Todos os direitos reservados. Ver `LICENSE`.

## Aplicação instalável (PWA)
- `manifest.webmanifest` e os ícones permitem instalar o MetaFlux no ecrã inicial do telemóvel ou do computador (botão "Instalar app").
- `sw.js` guarda a aplicação no aparelho, por isso abre e funciona sem internet. Os dados já estavam guardados localmente.
- Ao publicar uma alteração, aumente a constante `VERSION` em `sw.js` para os utilizadores receberem a nova versão.
