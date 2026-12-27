# CATÁLOGO // WESS

Site estático interativo com o catálogo de ferramentas: busca ao vivo, filtro por área/relevância/custo/onde roda, ordenação, favoritas (localStorage), ferramenta aleatória e detalhe expansível por card.

- `index.html` — arquivo único, sem build e sem dependência externa. Funciona no GitHub Pages e abrindo direto do disco (`file://`).
- Atalhos: `/` foca a busca, `Esc` fecha o card aberto.

## Publicar no GitHub Pages (repo público)

Nome sugerido do repo: `reaper-catalogo` (alternativa: `catalogo-ferramentas`).

1. Cria o repo público no GitHub: **New repository** → nome `reaper-catalogo` → **Public** → sem README/gitignore (já tem aqui).
2. Na pasta do site, sobe os arquivos:

```bash
cd catalogo-site
git init
git add index.html README.md
git commit -m "catalogo interativo"
git branch -M main
git remote add origin https://github.com/WessYu/reaper-catalogo.git
git push -u origin main
```

3. No repo: **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main` / `(root)` → Save**.
4. Em ~1 minuto o site fica em `https://wessyu.github.io/reaper-catalogo/`.

Atualizar depois: edita o `index.html`, `git add . && git commit -m "atualiza" && git push`. O Pages republica sozinho.

## Privacidade — lê antes de decidir

- **Conta grátis:** GitHub Pages só publica a partir de repo **público**, e o site fica público pra qualquer pessoa com o link.
- **Repo privado + Pages:** exige plano pago (Pro/Team). Mesmo assim o **site publicado continua público** — quem tem a URL acessa. Controle de acesso ao site do Pages (exigir login) só existe no GitHub Enterprise Cloud.
- Ou seja: repo fechado **não** esconde o site. Se um dia quiser o catálogo só pra ti, as opções são manter local (abrir o `index.html` no PC/celular), ou hospedar atrás de autenticação (ex.: Cloudflare Access na frente de um host estático).

Este catálogo foi conferido antes da publicação: não contém email, telefone, CPF ou dado pessoal — só o conteúdo das ferramentas.
