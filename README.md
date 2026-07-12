# Garion Projetos — WooCommerce Custom Store

Loja demonstrativa com customizações WooCommerce (dados fictícios, sem publicação real).

## Funcionalidades planejadas

- Tema customizado
- Checkout personalizado
- Campos extras no checkout/produto
- Cálculo de frete fictício
- Integração de API simulada (mock)
- Filtros de produtos
- Produtos variáveis
- Webhooks
- Painel de relatórios
- Customização de e-mails transacionais

## Requisitos

- WordPress 6.x+
- WooCommerce
- PHP 8.0+

## Estrutura

```
woocommerce-custom-store/
├── theme/                  # tema filho para a loja
├── mu-plugins/             # customizações WooCommerce
│   ├── checkout-fields.php
│   ├── shipping-mock.php
│   └── webhooks.php
└── data/
    └── sample-products.json
```

## Status

🚧 Em desenvolvimento inicial.
