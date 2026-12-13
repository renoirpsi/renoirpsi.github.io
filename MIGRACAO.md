# Migração futura: GitHub Pages para Cloudflare Pages

Decisão de Renoir em 13 de dezembro de 2026: começar enxuto, tudo no GitHub, uma conta só. Migrar para Cloudflare Pages depois, se ele mudar de ideia, sem prejuízo, porque o site é HTML estático e portátil.

## Por que não há prejuízo

- Os arquivos são HTML, CSS, imagens, sitemap e robots. Nenhum depende do GitHub.
- Canonical, Open Graph e sitemap já apontam para https://renoirpsi.com.br/, nunca para renoirpsi.github.io. Por isso o Google não precisa reaprender o endereço.
- O formulário usa FormSubmit para renoirpsi@gmail.com, que funciona em qualquer hospedagem. A ativação continua válida.
- _headers e _redirects já estão no repositório. O GitHub Pages ignora os dois. Cloudflare Pages e Netlify leem os dois na migração, sem retrabalho.
- O histórico do Git vai junto. Nada se perde.

## Passos da migração, quando Renoir pedir

1. Criar conta gratuita na Cloudflare com renoirpsi@gmail.com.
2. Criar projeto Pages conectado ao mesmo repositório GitHub. Sem comando de compilação, pasta de publicação é a raiz.
3. Testar no endereço de teste da Cloudflare, com NVDA, antes de mexer no domínio.
4. No Registro.br, trocar os servidores DNS para os da Cloudflare.
5. Na Cloudflare, ligar o domínio renoirpsi.com.br e o www ao projeto Pages. HTTPS é automático.
6. Conferir: página inicial, palestras.html, formulário, WhatsApp, sitemap.xml, robots.txt.
7. No Google Search Console, manter a mesma propriedade renoirpsi.com.br e reenviar o sitemap. Não criar propriedade nova.
8. Só desligar o GitHub Pages depois de o domínio responder pela Cloudflare.

## Inconvenientes objetivos, e como evitar

- DNS muda duas vezes na vida do projeto: Redirect.pizza para GitHub, depois para Cloudflare. Cada troca pode levar horas para propagar. Mitigação: testar tudo no endereço de teste antes, e fazer a troca uma vez, sem pressa.
- Nunca divulgar renoirpsi.github.io como endereço oficial. Divulgar sempre renoirpsi.com.br, para não criar links para o endereço temporário.
- Enquanto estiver no GitHub Pages, vale a ressalva dos termos sobre uso comercial. É o motivo para migrar se o site crescer ou se Renoir quiser rigor total.
