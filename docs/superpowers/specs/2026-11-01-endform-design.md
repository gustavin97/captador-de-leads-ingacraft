# Disparo do evento `endform`

## Intenção

Registrar no Google Tag Manager que o formulário foi concluído com sucesso antes de abrir o WhatsApp, permitindo configurar conversões sem alterar o fluxo atual do visitante.

## Escopo

- Após todas as validações do formulário passarem, adicionar `{ event: "endform" }` ao `window.dataLayer`.
- Disparar o evento imediatamente antes de `window.location.assign(...)`.
- Manter o redirecionamento e a mensagem do WhatsApp inalterados.

## Fora do escopo

- Não disparar o evento quando houver erro de validação.
- Não enviar dados pessoais do lead ao `dataLayer`.
- Não alterar configurações, tags ou acionadores dentro do Google Tag Manager.
- Não substituir o evento por `gtag` ou Meta Pixel.

## Abordagens consideradas

1. Inserir o `dataLayer.push` diretamente no handler do formulário (escolhida): menor mudança, adequada para um único evento e preserva a ordem necessária.
2. Criar um helper genérico de analytics: útil se houver vários eventos, mas adiciona abstração sem necessidade neste caso.

## Implementação

O handler `submit` garantirá a existência de `window.dataLayer`, adicionará o evento customizado `endform` e só então executará o redirecionamento para a URL do WhatsApp. A verificação será feita com o build TypeScript/Vite e inspeção do diff.
