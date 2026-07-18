# A Casa do Kiddo

Site companheiro do livro **Venha Ver Atrás da Porta** (Amanda Reznor / REV Studio).

Página única interativa: o leitor usa as dicas decifradas no livro para abrir cômodos e acender a última vela (`ACENDA`).

## Hospedagem gratuita (recomendado): GitHub Pages

1. Crie um repositório público (ex.: `casa-do-kiddo`).
2. Envie estes arquivos (`index.html`, `favicon.svg`).
3. Em **Settings → Pages → Source**, escolha a branch `main` e a pasta `/ (root)`.
4. URL típica: `https://SEU_USUARIO.github.io/casa-do-kiddo/`

Alternativas gratuitas igualmente boas para uma página estática:
- **Netlify Drop** (arrastar a pasta)
- **Cloudflare Pages**
- **Surge.sh** (`npx surge`)

## E o Blogger (amandareznor.com.br)?

**Não é a melhor hospedagem principal** para este site.

| | GitHub Pages / Netlify | Blogger |
|--|--|--|
| HTML/JS livre | Sim | Limitado (gadgets / HTML truncado) |
| `localStorage` | Sim | Depende do embed |
| Experiência fullscreen | Sim | Chrome do blog interfere |
| Manutenção | Arquivo estático | Frágil em temas antigos |

**Boa combinação:** hospede aqui (GitHub Pages) e, no Blogger, publique um post curto com:
- link em destaque para a Casa do Kiddo;
- ou um **iframe** apontando para a URL do GitHub Pages (se o tema permitir).

Assim o domínio da autora continua sendo a porta de entrada, e a interação fica em um host feito para páginas web.

### Modelo de post no Blogger

```html
<p>Abra as portas com as dicas do livro:</p>
<p><a href="https://SEU_USUARIO.github.io/casa-do-kiddo/"><b>Entrar na Casa do Kiddo</b></a></p>
<!-- opcional -->
<iframe src="https://SEU_USUARIO.github.io/casa-do-kiddo/" width="100%" height="720" style="border:0;border-radius:4px" title="A Casa do Kiddo"></iframe>
```

## Desenvolvimento local

Abra `index.html` no navegador (ou sirva com `python -m http.server`).
