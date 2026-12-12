# Onboarding BEMVI HUB | Mariel Osório

Site de onboarding em página única (HTML, CSS e JavaScript puros, sem build).

## Estrutura

```
index.html        página completa
assets/           logo, foto e ícones
vercel.json       cabeçalhos de segurança e bloqueio de indexação
robots.txt        pede aos buscadores que não indexem
```

- Fontes: Google Fonts (Fraunces e DM Sans), carregadas pela internet.
- Kickoff: o botão abre o e-mail da cliente já endereçado ao destinatário definido em `TO`, no final do `index.html`.
- A página tem `noindex`: não aparece no Google. Quem tiver o link consegue abrir.

## Testar localmente

Abra `index.html` no navegador, ou rode `npx serve .`.

## Publicar

1. Crie um repositório **privado** no GitHub e envie o código:

   ```
   git remote add origin https://github.com/SEU-USUARIO/onboarding-bemvi.git
   git push -u origin main
   ```

2. Na Vercel: **Add New > Project**, importe o repositório e clique em **Deploy**.
   - Framework Preset: **Other**
   - Build Command e Output Directory: deixe em branco
   - Root Directory: `./`

Cada `git push` na branch `main` publica uma nova versão automaticamente.

## Antes de enviar o link

- Atualize as datas das seções "Seus primeiros 15 dias" e "Sua agenda desta semana" se o início mudar.
- Confirme o destinatário `TO` no script e o texto da seção "Kickoff".
