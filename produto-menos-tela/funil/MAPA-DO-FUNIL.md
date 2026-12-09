# Mapa do funil: Menos Tela, Mesmo Sem Rede de Apoio

## Caminho da cliente

1. **Anúncio no Meta**, que leva para a página de vendas (`pagina-de-vendas/index.html`).
2. **Página de vendas.** Ela clica em "Quero o plano" e vai para o checkout.
3. **Checkout (Kiwify, Hotmart etc.)**
   - Produto principal: **R$ 37**
   - **Order bump** (caixinha para marcar): Caixa da Calma por **R$ 14,90**
4. **Upsell 1** (`pagina-de-vendas/upsell-1.html`): Comer Sem Tela por **R$ 37**
   - Se aceitar ou recusar, segue para o Upsell 2.
5. **Upsell 2** (`pagina-de-vendas/upsell-2.html`): 20 Minutos que Rendem por **R$ 27**
   - Se aceitar ou recusar, segue para a página de obrigado da plataforma.

## Arquivos para subir em cada produto da plataforma

| Produto na plataforma | Arquivo(s) entregue(s) | Preço |
|---|---|---|
| Menos Tela, Mesmo Sem Rede de Apoio | `Menos-Tela-Mesmo-Sem-Rede-de-Apoio.pdf` + `Bonus-1-30-Brincadeiras-Sem-Material.pdf` + `Bonus-2-Caixas-de-Atividades-por-Idade.pdf` | R$ 37 |
| Caixa da Calma (order bump) | `Order-Bump-Caixa-da-Calma.pdf` | R$ 14,90 |
| Comer Sem Tela (upsell 1) | `Upsell-1-Comer-Sem-Tela.pdf` | R$ 37 |
| 20 Minutos que Rendem (upsell 2) | `Upsell-2-20-Minutos-que-Rendem.pdf` | R$ 27 |

Os bônus são **grátis**: eles entram como arquivos extras do produto principal. Não crie um produto separado para eles.

## Texto do order bump (para colar no checkout)

**Título:** Sim, quero adicionar a Caixa da Calma por apenas R$ 14,90

**Descrição:** 36 cartões para imprimir e sortear quando a criança precisar desacelerar: logo depois que a tela desliga, depois de uma birra ou antes de dormir. Atividades de respirar, mexer o corpo, sentir e imaginar, com instruções de uso. PDF entregue no mesmo e-mail.

## Descrições curtas para cadastrar os produtos

**Menos Tela, Mesmo Sem Rede de Apoio:** Plano de 21 dias com 40 atividades para crianças de 1 a 6 anos brincarem sozinhas enquanto a mãe cozinha, toma banho ou trabalha. Inclui roteiros e páginas para imprimir, além de 2 bônus.

**Comer Sem Tela:** Plano de 14 dias para a criança comer sem o desenho ligado, sem chantagem e sem guerra na mesa. Inclui diário para imprimir.

**20 Minutos que Rendem:** Guia prático com 15 ideias de renda extra para mães que trabalham em casa, com custo inicial, cuidados, ficha de preço e plano de 7 dias. Não promete valores de ganho.

## O que você precisa fazer na plataforma

1. Criar os 4 produtos acima e subir os PDFs.
2. Configurar o order bump no checkout do produto principal.
3. Configurar o funil de upsell: Upsell 1 e depois Upsell 2.
4. Colocar os links gerados pela plataforma:
   - **Link do checkout:** em `CHECKOUT_URL`, no fim do arquivo `index.html`.
   - **Links de aceitar e recusar do Upsell 1:** em `UPSELL1_SIM` e `UPSELL1_NAO`, no fim do arquivo `upsell-1.html`.
   - **Links de aceitar e recusar do Upsell 2:** em `UPSELL2_SIM` e `UPSELL2_NAO`, no fim do arquivo `upsell-2.html`.
5. Ativar a garantia de 7 dias em todos os produtos.

## Cuidados

- Não use depoimentos inventados. Peça depoimentos reais às primeiras clientes.
- Nos anúncios do "20 Minutos que Rendem", nunca prometa valores ("ganhe R$ X por mês").
- As fotos foram geradas por IA. São ilustrativas e não devem ser apresentadas como clientes reais.
