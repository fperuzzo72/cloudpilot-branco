# CloudpilotEmu com o LCD branco

Cópia da versão 2.3.0 do [CloudpilotEmu](https://github.com/cloudpilot-emu/cloudpilot-emu)
(`cloudpilot-emu-page-2.3.0.zip`, do release oficial), publicada para rodar
num leitor e-ink colorido, onde o verde do LCD do Palm fica ruim.

Duas alterações. A cor de fundo do LCD dos aparelhos em tons de cinza passou
de `[135, 135, 105]` para `[255, 255, 255]` (em `web/common/helper/palette.ts`
no código-fonte; aqui, direto em `main.077cd391ace633b4.js`). A revisão desse
arquivo no precache do service worker (`ngsw-worker.js`) foi atualizada para o
novo md5. A segunda: o fundo da área do Graffiti, que vem num SVG de dentro do
núcleo, é trocado por branco quando a imagem é carregada (o verde
`#96a082` dos Palm em cinza, como o svgo o deixa; o filtro também lista o azul
`#b7cfd7` do m515, mas no aparelho a silkscreen do m515 continuou azul, e ficou
assim de propósito). E o manifesto ganhou o nome "CloudpilotEmu Branco", para não se
confundir com o original instalado no mesmo aparelho.

O CloudpilotEmu é software livre sob a GPL-3.0 (ver `LICENSE`); o código-fonte
está no repositório original. As ROMs não fazem parte deste repositório.

Cada publicação troca também a revisão (`revision.json` e a constante igual
dentro de `main.*.js`). É a comparação entre as duas que faz o app instalado
oferecer a atualização; sem isso a versão nova fica baixada e esperando.
