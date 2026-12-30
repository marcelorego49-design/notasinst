# Detector de notas

Aplicativo web que escuta o microfone e mostra na hora a nota que está soando. Funciona no celular e no computador, sem instalar programa nenhum.

## O que ele faz

- **Nota:** mostra a nota de uma voz ou instrumento, com oitava, frequência e afinação.
- **Acordes:** escuta uma música e indica o acorde provável e as notas mais fortes.
- **Como tocar:** desenha a nota ou o acorde no violão, guitarra, baixo, ukulele, cavaquinho e teclado. Também dá para escolher um acorde e ouvir.
- **Afinador:** para violão, guitarra, baixo, ukulele e cavaquinho; reconhece a corda e diz se é para apertar ou afrouxar.
- **Arquivo de áudio:** abre uma música do aparelho e anota os acordes com o minuto de cada um.
- **Som de outra aba:** no Chrome ou Edge do computador, escuta um vídeo que está tocando em outra guia.

O som é analisado no próprio aparelho e não é enviado para lugar nenhum.

## Como colocar no ar com o GitHub Pages

1. Crie um repositório público no GitHub, por exemplo `detector-de-notas`.
2. Toque em **Add file**, depois em **Upload files**, e envie todos os arquivos desta pasta, soltos, sem subpasta.
3. Toque em **Commit changes**.
4. Abra **Settings**, depois **Pages**. Em **Branch**, escolha `main` e a pasta `/ (root)`, e toque em **Save**.
5. Espere alguns minutos. O endereço será `https://SEU-USUARIO.github.io/detector-de-notas/`.

O microfone só funciona em endereço `https`, como o do GitHub Pages.

## Como instalar no celular

- **Android:** abra o endereço no Chrome, toque no menu e escolha a opção de adicionar à tela inicial.
- **iPhone:** abra no Safari, toque em compartilhar e escolha a opção de adicionar à tela de início.

## Arquivos

| Arquivo | Para que serve |
| --- | --- |
| `index.html` | O aplicativo inteiro |
| `manifest.webmanifest` | Nome e ícone para instalar no celular |
| `sw.js` | Faz o aplicativo abrir sem internet |
| `icon.png` | Ícone |

## Limites

No modo **Nota**, o ideal é um som por vez. Em música com muitos instrumentos, use **Acordes** e trate o resultado como uma sugestão: bateria, baixo e voz juntos podem confundir a detecção.
