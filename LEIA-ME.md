# Ricardo Transportes: HTML, CSS e JavaScript

Para visualizar com servidor local: `python -m http.server 8000` na pasta do projeto e abra http://localhost:8000.
Para publicar, envie todos os arquivos desta pasta para a pasta pública da hospedagem, mantendo assets/.

Não precisa instalar Node.js, React, dependências ou executar uma compilação.

## Arquivos
- index.html: conteúdo, estrutura, metadados, dados estruturados (LocalBusiness e FAQPage) e ícones SVG.
- styles.css: CSS estático (não depende de Tailwind no navegador), com os estilos do formulário, FAQ e acessibilidade no final.
- script.js: menu móvel, cabeçalho, animações, van do menu, configuração do WhatsApp, formulário de orçamento e medição de cliques.
- assets/hero-van.webp: imagem da capa (WebP, bem mais leve que o PNG anterior).
- assets/og-image.jpg: imagem de compartilhamento (WhatsApp, Facebook, etc.), 1200x630.
- apple-touch-icon.png, favicon.ico: ícones do site.
- robots.txt e sitemap.xml: indexação no Google.

## Antes de publicar
1. Troque `SEUDOMINIO.com.br` pelo domínio real em index.html (canonical, og:url, og:image, twitter:image, JSON-LD), sitemap.xml e robots.txt. Use a busca global do VS Code (Ctrl+Shift+H).
2. O número do WhatsApp e a mensagem padrão ficam no topo do bloco "Configuração central" em script.js (constante SITE). Se mudar o número, altere também o `href` de fallback e o JSON-LD no index.html.
3. Procure por `EDITAR` em index.html: são os pontos onde vale colocar dados reais (números do "Quem somos", depoimentos, horários e pontos de embarque, link do Facebook, respostas do FAQ).
4. Para medir cliques, descomente o bloco do Google Analytics no head e coloque seu ID. Os eventos `whatsapp_click` e `contato_click` já são enviados.
5. Depois de publicar, teste o link no https://developers.facebook.com/tools/debug/ para atualizar o preview do WhatsApp.

## Observações
O site não exibe endereço nem mapa, de propósito. O JSON-LD traz apenas cidade e estado.
