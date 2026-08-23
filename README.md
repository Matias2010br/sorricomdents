# Sorricomdents — landing page

Landing page de captação da **Sorricomdents**, clínica odontológica na Liberdade, São Paulo.
Responsável técnica: Dra. Tarciana Lima — CRO/SP 174436.

Página estática de arquivo único: HTML, CSS e JavaScript vanilla, sem framework, sem build e sem
dependências. As requisições externas são as fontes do Google Fonts e as três fotos da clínica,
servidas pelo Cloudinary.

```
index.html    a página inteira (CSS e JS embutidos)
```

## Imagens

As três fotos são as publicadas pela clínica no próprio perfil do Google e estão hospedadas no
Cloudinary, com o recorte aplicado pela URL:

- `sorricomdents/recepcao` — recepção, usada no hero e na imagem de Open Graph
- `sorricomdents/fachada` — fachada na Rua Barão de Iguape, 474
- `sorricomdents/consultorio` — consultório

Para trocar uma foto, basta substituir o asset no Cloudinary mantendo o mesmo public_id.

## Antes de publicar

**1. Confira o domínio nas meta tags.** O `index.html` aponta para `https://sorricomdents.vercel.app`.
Se o endereço final for outro, atualize `canonical`, `og:url` e `twitter:image` — sem isso o link
não gera prévia com imagem no WhatsApp.

**2. Decida se quer um CRM.** No fim do `index.html`, no bloco de configuração:

```js
var WHATSAPP = "5511961531036";   // DDI + DDD + número, só dígitos
var ENDPOINT = "";                // URL do CRM/backend
```

Com `ENDPOINT` vazio, o formulário valida os dados, monta a mensagem e o próprio paciente a envia
pelo WhatsApp — a página em momento nenhum afirma que a clínica já recebeu o pedido.
Ao preencher `ENDPOINT` com a URL de um serviço (Formspree, Zapier, n8n, etc.), o lead passa a ser
enviado também por `POST` JSON e o texto de confirmação muda automaticamente para
"Recebemos seu pedido".

Formato do JSON enviado:

```json
{ "nome": "", "telefone": "", "tratamento": "", "periodo": "", "origem": "landing" }
```

## Publicar

**Vercel** — site estático, sem build. Importe o repositório em vercel.com/new; framework "Other",
sem build command, root do projeto como output. Cada push na `main` republica.

**GitHub Pages** — em **Settings → Pages**, escolha `Deploy from a branch`, branch `main`, pasta
`/ (root)`.

## Conformidade

O conteúdo segue o Código de Ética Odontológica e a **Resolução CFO 196/2019**:

- não há preços, promoções, descontos nem condições de pagamento;
- não há fotos de antes e depois de pacientes;
- não há promessa de resultado — as descrições clínicas remetem à avaliação;
- o nome e o CRO da responsável técnica aparecem no cabeçalho e no rodapé.

As fotos e as três avaliações reproduzidas na página foram publicadas no perfil da clínica no
Google. A política de privacidade (modal na própria página) descreve o tratamento de dados conforme
a LGPD — e é fiel ao funcionamento real: sem `ENDPOINT` configurado, nada é armazenado nem
transmitido a servidores da clínica.

## Contato da clínica

Rua Barão de Iguape, 474 — Liberdade, São Paulo/SP, CEP 01507-001
WhatsApp e telefone: (11) 96153-1036
Instagram: [@_sorricomdents](https://www.instagram.com/_sorricomdents/)
Seg–sex 9h–19h · Sáb 9h–16h · Dom fechado
