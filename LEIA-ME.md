# Uno Óticas — landing page (base: demo Grau)

## Rodar
```
npm i
npm run dev      # abre em http://localhost:5181
npm run build    # gera dist/ para subir na hospedagem (Vercel, Netlify, Hostinger)
```
Precisa de Node 18+ e internet no `npm i` (three, gsap, lenis, optician-sans, vite).

## O que já é da Uno
- Cor: fundo laranja da marca (#f06c2a na tela; o WebGL desenha #fe783c porque o mapeamento de tons escurece um pouco), texto branco; o trecho de sol e o do processo continuam em papel claro.
- Logo: "UNO" desenhado em traço (loader, nav, rodapé, favicon) + "ÓTICAS" fino; "UNO ÓTICAS" na tampa do estojo, com feltro laranja.
- Fonte: Montserrat (OFL, em `public/fonts/`), a mais próxima do logo. A Satoshi da demo saiu.
- Textos tirados do Instagram @unooticas (set–out/2026) e do Google: exame de vista gratuito, Varilux / Crizal / Transitions, solar com grau, parcelamento em até 12x, envio para todo o Brasil, nota 4,9 (106 avaliações), endereços das lojas.
- Formulário: escolhe a loja (6 unidades) e o período e abre o WhatsApp daquela loja com a mensagem pronta para agendar o exame.

## O que ainda é da demo / falta mandar
1. **Fotos**: os 4 cartões das lentes, a praia e as 4 fotos do processo são da demo (`public/img/`). Trocar por fotos das lojas Uno (lentes e praia: 3:2, 1536 px+, sem texto; processo: 2:3 e 3:2, 1024 px+).
2. **Modelos e preços das armações**: Quadrada, Gatinho, Aviador e Redonda são da demo; o preço virou "Parcela em até 12x".
3. **Horários de cada loja** (só o horário de exame está no Instagram) e o **endereço da Vila Formosa**.
4. **CNPJ** para a linha legal.
5. **Promoção atual**: as do Instagram (aniversário, Varilux até 09/10, Outubro Rosa) já venceram, então ficaram fora. Mande a de agora que eu encaixo.
6. Frases técnicas das lentes (visão simples, multifocal, antirreflexo, lente fina) são genéricas: conferir com a loja.

O guia técnico completo do projeto está em `CLAUDE.md` (seção "Personalizar").

## Rolagem (dez/2026)

- Metade da rolagem: `PASSO` 1 em `src/motion/roteiro.js` (era 2).
- O filme segue a rolagem na hora, sem teto de velocidade, em `src/motion/diretor.js`.
- Sem o ímã das paradas (lenis/snap) e sem a parede do fim; o estojo acelera sozinho se a pessoa passar direto.
- Lenis mais rápido: `lerp` 0,16 e `wheelMultiplier` 1,15.
- Resolução máxima 1,25× no celular e 1,5× no computador, com ajuste automático.
- Modo leve (dez/2026): resolução máx. 1×, começa em 0,8 e cai até 0,5; raymarching dos óculos com 72 passos (eram 120) e do estojo com 70 (eram 110); oclusão com 2 amostras.
- Diagnóstico: abra `http://localhost:5181/?fps` para ver fps, ms por quadro e a escala no canto da tela.
- Texto nítido de novo (dez/2026): a página e as lentes ficam na resolução da tela (até 1,5×). Só a armação e o estojo desenham num alvo menor (`rtArm` no `palco.js`, camada 1), que começa em 75% e se ajusta sozinho até 45%; as lentes testam a profundidade desse alvo para ficarem atrás do aro.
- Dez/2026 (última): rolagem de volta ao original da demo (PASSO 2, Lenis 0,065/0,8, ímã das paradas, teto 0,75 tela/s, parede do fim). Armação 3D em resolução cheia (cai até 70% só se o quadro passar de 18 ms), raymarching com 96 passos.
