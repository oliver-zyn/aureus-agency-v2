# Aureus Agency

Landing page feita para um cliente real, a agência de marketing digital Aureus Agency (hoje Aureus Marketing). A página apresenta a agência, os serviços e os canais de contato.

**Site no ar:** https://aureus-agency-v2.vercel.app

![Demo](docs/demo.png)

## Funcionalidades

- Página única com chamada principal e as seções Sobre, Serviços e Contato, acessadas pelo menu
- Oito serviços da agência, de gestão de redes sociais e tráfego pago a desenvolvimento de software
- Contato pelo WhatsApp e links para Instagram, Facebook e TikTok
- Menu fixo que muda de cor ao rolar a página, com menu próprio no celular
- Layout responsivo, do celular ao desktop

## Stack

- Next.js 14 (Pages Router) com TypeScript
- Tailwind CSS
- shadcn/ui (Radix UI e class-variance-authority)
- Phosphor Icons
- ESLint com a config da Rocketseat
- Deploy na Vercel

## Como rodar

```bash
# pré-requisito: Node.js 18.17 ou mais recente
npm install
npm run dev      # http://localhost:3000

npm run build    # build de produção
npm run start    # serve o build
npm run lint     # lint
```

O projeto não usa variáveis de ambiente.

## Status

Concluído. O site está publicado na Vercel.
