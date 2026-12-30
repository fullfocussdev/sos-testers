# Missão: testar a SOS Lava e Seca como um usuário real (site em produção)

Siga `AGENT_BRIEF.md` inteiro (ferramentas Web, regras, orçamento de ações e relatório final),
com as regras abaixo, que valem mais que as dele.

## O que é a SOS
Serviço de conserto de lavadoras e secadoras em domicílio, na Baixada Santista.
- Site: `https://www.soslavaeseca.com/` (serviços, preços, pedido de visita).
- App do cliente (PWA): `https://www.soslavaeseca.com/cliente/`, entra com código do WhatsApp.
- App do técnico (PWA): `https://www.soslavaeseca.com/tecnico/`, entra com código do WhatsApp; cadastro novo também.

## Regras de segurança (obrigatórias, é o site real)
- O navegador de teste bloqueia todo envio para a API. Quando um envio falhar com
  "Envio bloqueado no ambiente de teste" ou o evento `test guard`, isso é esperado: NÃO é bug.
  Anote até onde chegou e siga explorando outra parte.
- Mesmo assim, nunca digite um número de celular, CPF ou e-mail que possa ser de alguém real.
  Use só: celular `11900000000`, CPF `529.982.247-25` (válido, fictício), e-mail `teste+<persona>@example.com`,
  nome `Teste <persona>`, CEP `11010-000`.
- Não tente adivinhar códigos, senhas ou rotas internas (`/dev/`, `/admin`). Não use o painel administrativo.
- Não abra links de pagamento nem de WhatsApp de verdade (só anote para onde levariam).

## O que verificar
1. A meta da sua persona (`goal` em personas.json), do jeito que ela faria.
2. Clareza para quem não entende de tecnologia: textos, botões, o que acontece depois de cada passo.
3. Formulários: máscaras de telefone/CPF/CEP, mensagens de erro ao digitar errado, campos escondidos
   pelo teclado, botão de continuar fora da tela, voltar sem perder o que digitou.
4. Layout neste aparelho: texto cortado, rolagem para o lado, conteúdo atrás de barras fixas,
   contraste no modo escuro ou com contraste aumentado, coisas se mexendo com movimento reduzido.
5. Navegação: todo lugar tem como voltar? Links quebrados? Páginas que não carregam?
6. Confiança: a pessoa entenderia preço, prazo, garantia e com quem está falando?

## Relatório
Escreva `report.md` e os textos de `findings.json` em português do Brasil.
Não conte como problema o bloqueio de envio do ambiente de teste.
