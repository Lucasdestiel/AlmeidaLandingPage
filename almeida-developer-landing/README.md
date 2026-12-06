# Almeida Developer — Landing Page

Landing page comercial da **Almeida Developer**, com identidade visual dark & red e foco em apresentar serviços, demonstrar projetos e gerar contatos pelo WhatsApp.

## Conteúdo
- Apresentação da marca e proposta de valor
- Serviços: landing pages, cardápios digitais e sites profissionais
- Portfólio com links para PhotoPage e Forno & Brasa
- Etapas de trabalho
- Chamadas para orçamento via WhatsApp
- Layout adaptado para desktop e dispositivos móveis

## Publicação
O projeto é estático e pode ser publicado no GitHub Pages, Netlify ou hospedagem tradicional.

Para publicar no GitHub Pages:
1. Envie os arquivos para um repositório.
2. Acesse **Settings → Pages**.
3. Selecione a branch principal e a pasta raiz.
4. Salve e aguarde a publicação.

## Segurança e privacidade
- Não há backend, banco de dados, login ou armazenamento de dados pessoais.
- Não há formulário que colete ou envie dados do visitante.
- Os CTAs abrem uma conversa no WhatsApp por meio de um link `wa.me`.
- Links externos abertos em nova aba usam `rel="noopener noreferrer"`.
- A página inclui uma Content Security Policy (CSP) restritiva via meta tag.
- Scripts e estilos próprios são carregados de arquivos locais.

**Importante:** políticas de segurança via cabeçalhos HTTP configurados no servidor (como `Strict-Transport-Security`, `X-Content-Type-Options`, `Referrer-Policy` e `Permissions-Policy`) devem ser configuradas também na hospedagem. A meta CSP não substitui os cabeçalhos HTTP. Use HTTPS e mantenha os arquivos e links revisados.

## Personalização
O número de WhatsApp já está configurado como `+55 41 98428-3761` nos links de contato. Para alterá-lo, atualize os links `https://wa.me/5541984283761` em `index.html`.

As imagens ilustrativas são carregadas do Unsplash e precisam de conexão com a internet. Os links dos projetos abrem os respectivos sites em uma nova aba.

---
Desenvolvido para **Almeida Developer**.
