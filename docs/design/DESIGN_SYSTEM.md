# Lyap Design System V1.0 — Beta 1
Referências: concepts internos UI-001–005 aprovados; UI-006–010 complementares. Logo BRAND-001 prevalece sobre símbolos improvisados nas telas. Esta especificação traduz a referência visual em tokens implementáveis; dimensões abaixo são propostas, não medidas exatas das imagens.

| Token | Valor proposto | Uso |
|---|---|---|
| --nav | #111421 | sidebar e ações neutras |
| --canvas | #EDECE8 | fundo warm gray |
| --surface | #F7F6F3 | cards |
| --text | #111421 | texto primário |
| --muted | #555869 | texto secundário |
| --coral | #FA795D | início do gradiente |
| --pink | #ED509E | fim do gradiente |
| --soft-coral | #F7C9C4 | ícones e fundos |
| --border | #D8D5D1 | divisórias |
| --success | #166534 | conclusão |
| --warning | #92400E | pendência |
| --error | #B91C1C | falha |

Gradiente de marca 120deg coral→pink, preferencialmente decorativo; texto sobre gradiente deve ter contraste verificado, usar overlay ou texto escuro quando necessário. Não usar cor como único indicador. Foco visível 2px com offset. Inter como fonte inicial, fallback system-ui; Plus Jakarta Sans alternativa mediante revisão. Escala 12/14/16/20/24/32px, line-height 1.4–1.6, números tabulares para métricas. Equações KaTeX, código monospace.

Spacing 4,8,12,16,24,32,48; raio 8 (inputs),12 (cards pequenos),20 (cards principais),999 (chips). Sombras discretas, sem blur excessivo. Desktop sidebar 72–88px recolhida/220–248px expandida; header ~64px; conteúdo padding 24px; grid 12 colunas, gap 16–24px; painel contextual 300–360px quando houver espaço. Breakpoints propostos 768/1024/1280; mobile empilha cards e usa drawer de navegação. Sem scroll horizontal global. Em labs, rolagem localizada e opção ampliar viewport; não esmagar editor/3D em celular.

Ícones Lucide 18–24px, labels e tooltip; logotipo oficial em header/sidebar/login, versão clara/escura derivada do original sem redesenhar símbolo. Ilustrações 3D decorativas não bloqueiam leitura; carregamento lazy. Não copiar fundos azuis de borda, avatares, números ou planos pagos ilustrativos. Gráficos com eixos/unidades, legenda, tabela acessível e estados sem dados.

Motion 120–250ms para transições de UI; prefers-reduced-motion; sem animações contínuas nos formulários. Tema escuro opcional nos labs, não substituir tema claro oficial. WCAG 2.2 AA como meta: contraste texto normal 4.5:1, grande 3:1, controles 3:1 quando aplicável, teclado, foco, leitores de tela, zoom 200%, alvos preferenciais 44px. Validar antes de homologar.

