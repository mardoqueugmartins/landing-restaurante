# Família Alagoana · Landing page de conversão

Landing page para um restaurante de comida caseira alagoana na Pajuçara, em Maceió. A página tem um único objetivo: **fazer o visitante reservar uma mesa**.

**🔗 Ver no ar:** https://mardoqueugmartins.github.io/landing-restaurante/

> Projeto de estudo (Semana 02 da minha Jornada FullStack). O restaurante, os depoimentos e os números são fictícios.

---

## Prints

| Celular (360px) | Desktop (1440px) |
| :---: | :---: |
| <img src="docs/print-mobile.png" alt="Landing page da Família Alagoana na versão celular" width="280" /> | <img src="docs/print-desktop.png" alt="Landing page da Família Alagoana na versão desktop" width="560" /> |

---

## O desafio

Um restaurante local é encontrado no Google ou no Instagram, mas perde clientes porque não tem um lugar claro para **reservar**. O problema proposto era criar uma página que transforme visita em contato, como se fosse para um cliente de verdade:

- HTML semântico, sem framework de CSS
- Responsiva de 360px a 1440px
- Formulário acessível com validação nativa
- Botão de WhatsApp visível no celular
- Prova social e chamada para ação clara
- Lighthouse 90+ em Performance, Acessibilidade e SEO

## A solução

Antes do código escrevi um [briefing](BRIEFING.md) com o público (famílias, casais e turistas), o diferencial (35 anos de receitas de família) e **uma única ação principal**. Cada seção existe para levar o visitante até essa ação:

| # | Seção | Papel na conversão |
| - | --- | --- |
| 1 | **Topo** | Logo, menu com âncoras e o botão "Reservar mesa" sempre à vista |
| 2 | **Hero** | A promessa em uma frase ("35 anos servindo o sabor de Alagoas…") e o botão de ação |
| 3 | **Destaques do cardápio** | Mostra os pratos e os preços, o que tira a dúvida "quanto vou gastar?" |
| 4 | **Prova social** | Nota no Google e depoimentos, porque outras pessoas confirmam a promessa |
| 5 | **Sobre** | A história da família, que gera confiança e diferencia do vizinho |
| 6 | **Horário e localização** | Tabela de horários, endereço e link para o mapa |
| 7 | **Reserva** | O formulário, onde a conversão acontece |
| 8 | **WhatsApp fixo** | Atalho para quem prefere conversar, sempre no canto da tela do celular |

---

## Decisões de design

### Paleta tirada do logo

As cores vieram do próprio logo: o terracota da panela de barro, o marrom da madeira e o bege da areia. Todas ficam em variáveis CSS (`:root`), então uma troca de cor muda a página inteira.

| Uso | Cor | Contraste |
| --- | --- | --- |
| Texto sobre o fundo | `#2b1d14` sobre `#f6eedf` | ~14:1 ✅ |
| Botões | `#f6eedf` sobre `#b5482a` | ~4.6:1 ✅ (AA) |
| WhatsApp | `#ffffff` sobre `#1a7f3c` | ~5:1 ✅ (AA) |
| Contorno de foco | `#6fa8d6` | usado só em contorno (pede 3:1), nunca como cor de texto |

### Mobile-first

O CSS base é o do celular, com uma coluna. Um único `@media (min-width: 768px)` acrescenta o layout de desktop: o hero passa para duas colunas, com o texto de um lado e a foto do outro. O cardápio e os depoimentos usam `repeat(auto-fit, minmax(250px, 1fr))` e escolhem sozinhos quantas colunas cabem, sem precisar de media query.

### Um objetivo só

Todos os botões de ação levam ao mesmo lugar, a reserva. Não há "pedir delivery" nem redes sociais competindo pela atenção. Menos escolhas significam mais conversões.

### Tipografia

Uso a fonte do sistema (`system-ui`). Ela aparece na hora, sem baixar nenhum arquivo, e já é bem desenhada em cada aparelho.

---

## Acessibilidade

- Estrutura semântica: `header`, `nav`, `main`, `section` com `h2`, `article`, `figure`/`blockquote`/`figcaption`, `address` e `footer`
- Um único `h1` e hierarquia de títulos sem pular níveis
- Todo campo do formulário tem `label` ligado por `for`/`id`
- Validação nativa (`required`, `type="tel"`, `type="date"`, `min`/`max`), que bloqueia o envio errado sem JavaScript
- Foco visível em links e botões com `:focus-visible`
- `alt` descritivo em todas as imagens; o botão do WhatsApp tem `aria-label`
- Tabela de horários com `caption`, `thead` e `th` com `scope`

## Performance

- Imagens em **WebP**, com `width` e `height` para reservar o espaço e evitar que a página "pule"
- `loading="lazy"` nas imagens abaixo da primeira tela; a imagem principal carrega imediatamente
- Nenhum framework, nenhuma fonte externa e nenhum JavaScript
- `aspect-ratio` e `object-fit: cover` para fotos uniformes sem distorção

## Resultado no Lighthouse (mobile)

| Performance | Acessibilidade | Boas práticas | SEO |
| :---: | :---: | :---: | :---: |
| **99** | **100** | **96** | **100** |

---

## Tecnologias

- HTML5 semântico
- CSS3: Flexbox, Grid, variáveis CSS, media queries e `position: fixed`
- GitHub Pages para a publicação

## Como rodar localmente

```bash
git clone https://github.com/mardoqueugmartins/landing-restaurante.git
cd landing-restaurante
python3 -m http.server 8000
```

Depois abra `http://localhost:8000` no navegador.

## Estrutura

```
landing-restaurante/
├── index.html      # estrutura da página
├── style.css       # estilos mobile-first
├── BRIEFING.md     # planejamento antes do código
├── assets/         # logo
└── docs/           # prints do README
```

## Próximos passos

- [ ] Trocar as imagens de exemplo por fotos reais dos pratos
- [ ] Converter o logo de PNG para WebP
- [ ] Enviar o formulário direto para o WhatsApp do restaurante, com a mensagem montada a partir dos campos
- [ ] Adicionar dados estruturados (`Restaurant` em JSON-LD) para aparecer melhor no Google

---

Feito por **Mardoqueu Martins** · [LinkedIn](https://www.linkedin.com/in/mardoqueumartins/)
