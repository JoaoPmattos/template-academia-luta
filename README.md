# Template · Academia de lutas

Site completo para academia de Muay Thai e Jiu-Jitsu, com várias unidades, turmas kids e agendamento de aula experimental pelo WhatsApp. É um modelo sem marca, com dados de exemplo.

**[Ver o site no ar](https://joaopmattos.github.io/template-academia-luta/)**

![Página inicial no desktop](docs/preview.png)

<img src="docs/celular.png" alt="Página inicial no celular" width="280">

## Páginas

- **Início:** hero com aula experimental, modalidades, turma kids, equipe, grade de horários, avaliações e unidades com mapa e "Traçar rota".
- **Modalidades:** `muay-thai/`, `jiu-jitsu/` e `luta-infantil/`.
- **Unidades:** `unidade-centro/`, `unidade-zona-norte/` e `unidade-zona-sul/`, cada uma com endereço, horários e mapa.
- **Política de privacidade:** `politica-de-privacidade/`.

## Como foi feito

- HTML, CSS e JavaScript puros: sem framework, sem build e sem back-end.
- Páginas internas com conteúdo próprio, cada uma com seus metadados (title, description, Open Graph) e dados estruturados JSON-LD.
- SEO local: `sitemap.xml`, `robots.txt`, breadcrumbs e perguntas frequentes marcadas como FAQPage.
- Desempenho: imagens WebP em vários tamanhos (`srcset`), fontes locais e nenhuma biblioteca externa.
- Segurança: cabeçalhos prontos para a hospedagem (`_headers`, `vercel.json`) com Content-Security-Policy.
- LGPD: página de política de privacidade e nenhum rastreador ativo. A CSP já libera o Umami, que mede visitas sem cookies, se você quiser usar.
- Responsivo de 360px a telas largas, com barra fixa de contato no celular.
- Acessibilidade: link "pular para o conteúdo", foco visível, textos alternativos e `prefers-reduced-motion`.

## Para usar com um cliente

1. Troque os textos marcados como exemplo (nome, cidade, registro profissional, endereço, WhatsApp).
2. Troque as imagens de `img/` pelas fotos reais, mantendo os mesmos nomes e tamanhos.
3. Ajuste as cores nas variáveis do topo do `styles.css`.
4. Atualize o domínio em `sitemap.xml`, `robots.txt` e nas tags canônicas.

As fotos deste repositório são ilustrações ou imagens de banco de imagens. Os nomes, endereços e números são fictícios.

---

Feito por [João Pedro Mattos](https://joaopmattos.github.io/Portfolio-V2/), dev front-end.
