# Site Renoir França — nova versão

Site estático, sem React e sem processo de compilação. Arquivos: index.html, palestras.html, style.css, favicon.svg, sitemap.xml, robots.txt, obrigado.html, assets com as duas fotos originais do Manus.

## Como atualizar, por conversa com o Muse

Renoir não precisa aprender Git. Ele diz no chat, por exemplo:
- Adicione este recado: ...
- Troque a foto da palestra por esta foto.
- Remova o segundo depoimento.
- Mude a ordem: Palestras antes de Atendimentos.

O Muse edita o arquivo, publica no GitHub e confirma o link testado.

## Recados

A seção Recados fica em index.html, na lista com class="recados-list". Cada recado é um item <li>. Adicionar, remover ou reordenar é só mexer nessa lista.

## Formulário

O formulário usa FormSubmit, sem conta e sem servidor, e envia para renoirpsi@gmail.com.
Na primeira mensagem enviada pelo site, o FormSubmit envia um e-mail de ativação para renoirpsi@gmail.com. Renoir precisa clicar no link de ativação. Sem esse clique, as mensagens seguintes não chegam.
Campos ocultos: _subject, _template table, _next para obrigado.html, _captcha false e campo-armadilha _honey invisível, para não travar leitores de tela com captcha visual.

## Publicação

Hospedagem: GitHub Pages, repositório público renoirpsi/renoirpsi.github.io, criado em 13 de dezembro de 2026.
Endereço de teste: https://renoirpsi.github.io/ — não divulgar, divulgar sempre https://renoirpsi.com.br/
Falta ativar o Pages, testar com NVDA e, depois da aprovação, mudar o DNS no Registro.br.

## Pendências de conteúdo, sem inventar

- Endereço do atendimento presencial: confirmado, Jitirana Espaço Terapêutico, R. Cel. João Medeiros, 1856, Lagoa Nova, Natal/RN, CEP 59077-000.
- Duração da sessão: 50 minutos, confirmado.
- Horários: informados no primeiro contato, não publicados.
- Valores: não publicados, por decisão de Renoir em 10 de dezembro de 2026. Sem informação de recibo, também por decisão dele.
- Telefone exibido, além do WhatsApp: pendente.
