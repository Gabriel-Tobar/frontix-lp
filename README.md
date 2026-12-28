# 🟧 Frontix: landing page

> **O fornecedor por trás da sua loja.**
> Landing page de um SaaS por assinatura que conecta quem vende no Mercado Livre, na Shopee, na Shopify e no TikTok Shop a vários fornecedores de produtos.

![HTML](https://img.shields.io/badge/HTML5-000000?style=for-the-badge&logo=html5&logoColor=FF3D00)
![CSS](https://img.shields.io/badge/CSS3-000000?style=for-the-badge&logo=css&logoColor=FF3D00)
![JavaScript](https://img.shields.io/badge/JavaScript-000000?style=for-the-badge&logo=javascript&logoColor=FF3D00)
![Sem dependências](https://img.shields.io/badge/depend%C3%AAncias-zero-FF3D00?style=for-the-badge)

O site inteiro está em **um único arquivo**, `LP Frontix.html`, com cerca de 120 KB. Estilos, scripts, fonte, logo e ícones estão dentro dele. Não há framework, build nem instalação.

---

## 🚀 Como abrir

Dê dois cliques em `LP Frontix.html`. Ele abre no navegador e funciona até sem internet.

Para editar, abra o arquivo no VS Code. A extensão **Live Server** atualiza a página a cada vez que você salva.

---

## ⚙️ Configure antes de publicar

No começo do `<script>`, perto do fim do arquivo, fica o bloco `CONFIG`:

```js
const CONFIG = {
  whatsapp: '',          // só números, com DDI e DDD. Ex.: '5511999999999'
  email: '',             // Ex.: 'suporte@seudominio.com.br'
  video: '',             // link do YouTube ou de um .mp4
  checkout: { 'Starter': '', 'Sênior': '', 'Inteligente': '' }
};
```

| Campo | Preenchido | Vazio |
|---|---|---|
| `whatsapp` | O link do rodapé abre a conversa | O link só leva ao rodapé |
| `email` | O rodapé mostra o endereço e abre o e-mail | O link só leva ao rodapé |
| `video` | O play abre o seu vídeo | O play roda a animação de 20 segundos |
| `checkout` | O botão do plano abre o pagamento | O botão abre o WhatsApp com o nome do plano na mensagem. Sem WhatsApp, leva ao rodapé |

### ✅ Checklist de publicação

- [ ] Preencher o `CONFIG`
- [ ] Trocar os preços de exemplo ($19, $39 e $79) pelos reais
- [ ] Conferir os itens de cada plano
- [ ] Confirmar as promessas do texto: reembolso em 7 dias, estoque sincronizado, IA e rastreio
- [ ] Confirmar o direito de uso da logo e do nome
- [ ] Testar todos os botões em um celular de verdade

---

## 🧭 Seções

| Seção | Âncora | O que tem |
|---|---|---|
| **Navbar** | | Reta e sem linha no topo. Ao rolar, encolhe, arredonda, ganha borda e fica fixa |
| **Início** | `#inicio` | Frase que alterna os marketplaces, ícones flutuantes e painel com pedidos chegando |
| **Vantagens** | `#vantagens` | Entrega rápida, garantia de 7 dias e IA integrada, em cards que fixam e empilham |
| **Catálogo** | `#catalogo` | Roda giratória com 12 categorias |
| **Comece por aqui** | `#comece` | Vídeo que cresce com a rolagem |
| **Planos** | `#planos` | Starter, Sênior (recomendado) e Inteligente |
| **Quem somos** | `#quem-somos` | Logo animada com fornecedores em órbita e a história desde 2022 |
| **Rodapé** | `#suporte` (coluna de suporte) | Navegação rápida, suporte, direitos e créditos |

---

## 🎨 Identidade visual

| Cor | Hex | Variável | Uso |
|---|---|---|---|
| 🟧 Laranja | `#FF3D00` | `--laranja` | Destaque, plano recomendado |
| 🟠 Âmbar | `#FF8A2B` | `--ambar` | Rastro dos botões, card de garantia |
| 🍑 Pêssego | `#FFE3D1` | `--pessego` | Fundos suaves |
| ⬛ Preto | `#000000` | `--preto` | Textos e botões |
| ⬜ Branco | `#FFFFFF` | `--branco` | Fundo principal |
| ◽ Névoa | `#F4F4F6` | `--nevoa` | Catálogo, rodapé e apoio |

As variáveis ficam no `:root`, no começo do CSS. Alguns tons do degradê das lâminas e da logo estão escritos direto no código. Para mudar a marca toda, busque também por `#FF3D00`.

**Tipografia:** Poppins nos pesos 400, 500 e 600, embutida no arquivo.

---

## ✨ Animações

- **Lâminas laranja:** ondulam devagar e sobem perto do mouse.
- **Botões:** a ponta da seta da logo atravessa o botão e troca a cor.
- **Títulos:** cada palavra sobe de dentro de uma máscara.
- **Ícones do início:** flutuam e acompanham o mouse e a rolagem.
- **Painel:** começa inclinado e endireita com a rolagem, enquanto os pedidos mudam de status.
- **Cards de vantagens:** o seguinte cobre o anterior, cada um com a sua animação.
- **Roda do catálogo:** gira sozinha, aceita arraste e pausa com o mouse em cima.
- **Planos:** entram em leque, contam o preço e inclinam com o mouse.

Quem ativa a opção "reduzir movimento" no aparelho vê uma versão calma da página.

---

## 🛠️ Edições comuns

**Trocar um preço.** Mude os dois números, porque um é o texto e o outro alimenta a contagem:

```html
<b data-preco="39">$39</b>
```

**Editar o catálogo.** Altere a lista `CATS`. Cada linha tem ícone, nome e texto:

```js
['headphones', 'Eletrônicos', 'Fones, caixas de som e carregadores.'],
```

> A roda foi calculada para **12 categorias**. Troque os textos à vontade, mas mantenha 12 linhas para o círculo fechar certo.

**Outras partes do conteúdo**

| Quero mudar | Procure por |
|---|---|
| Frases que alternam no título | `id="giro"` |
| Ícones espalhados no início | `APPS` |
| Pedidos do painel | `PEDIDOS` |
| Textos que a IA digita | `TEXTOS` |
| Cenas da animação do vídeo | `class="cena"` |
| Título e descrição no Google | `<title>` e `<meta name="description">` |

Os ícones são chamados pelo nome e precisam existir no bloco de `<symbol>` do arquivo. Para usar um novo, adicione o `<symbol>` dele ali.

---

## 📱 Responsividade

| Largura | O que muda |
|---|---|
| Até 1100px | O painel perde o menu lateral |
| Até 1000px | Os ícones do início vão para cima do título |
| Até 940px | Entra o menu hambúrguer e as colunas viram uma só |
| Até 700px | Layout de celular, com vídeo em formato vertical |

Testado no Chrome em larguras de 320 a 1920px. Vale conferir também no Safari e no Firefox antes de publicar.

---

## 🌐 Como publicar

1. Renomeie `LP Frontix.html` para `index.html`.
2. Envie o arquivo para a hospedagem:
   - **Vercel ou Netlify:** suba a pasta que contém o `index.html`.
   - **Hostinger, cPanel e similares:** coloque o arquivo em `public_html`.
3. Aponte o domínio e teste os botões no endereço final.

---

## 📄 Créditos

- **Fonte:** [Poppins](https://fonts.google.com/specimen/Poppins)
- **Ícones de interface:** [Lucide](https://lucide.dev)
- **Ícones de marcas:** [Simple Icons](https://simpleicons.org), com exceção do ícone do Google

Mercado Livre, Mercado Pago, Shopee, Shopify, Google, TikTok e as demais marcas citadas pertencem aos seus donos.

---

<div align="center">

**Created by Gabriel Tobar**

© 2026 Frontix. Todos os direitos reservados.

</div>
