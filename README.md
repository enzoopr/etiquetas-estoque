# Etiquetas de estoque

Gera etiquetas para prateleiras e caixinhas bin:
- Prateleira: 10 x 5 cm, QR Code à esquerda e texto à direita na faixa central de 80 mm. Margens laterais livres de 10 mm para dobra.
- Caixinha bin: três etiquetas de 30 x 50 mm por adesivo de 100 x 50 mm. QR de 23 mm na área superior de 3 x 3 cm, endereço abaixo e trecho final ampliado. O texto pode ultrapassar a área superior de 3 x 3 cm.

- Uma etiqueta por linha digitada.
- Setas para cima nas etiquetas maiores: seleção manual por etiqueta como padrão.
- Modo automático opcional: interpreta A3, A4 etc. ou "Nível 3" como nível; use somente após confirmar o padrão do endereço.
- O conteúdo integral do endereço é preservado no QR Code, incluindo acentos e zeros.
- Importação de CSV, XLSX e XLS (primeira aba).
- Download de modelo Excel.
- Tamanho do texto ajustável: 12 a 96 pt nas prateleiras e 8 a 64 pt no trecho final dos bins, com redução automática para caber.
- Impressão ou PDF conforme o formato escolhido.
- Arquivos importados são processados no navegador.

## Executar localmente

Requer Node.js 22 ou superior. Execute npm start e abra http://localhost:3000.
Não há dependências para instalar.
Também é possível abrir index.html diretamente no navegador, sem servidor.

## Railway

Crie um projeto a partir deste repositório e selecione a branch main.
O Dockerfile e o arquivo railway.json estão na raiz. O servidor usa a porta
fornecida pelo Railway em PORT. A rota /health verifica a aplicação.
Depois de publicar, gere um domínio público nas configurações do serviço.

## Impressão

Prateleiras: papel 100 x 50 mm, escala 100%, sem margens.
Bins: papel 100 x 50 mm, escala 100%, sem margens. Cada adesivo leva até 3 etiquetas (uma linha de três colunas), com margens externas de 5 mm e contornos para recorte.
Desative cabeçalhos e rodapés nos dois formatos.
Faça uma impressão de teste dos bins e confira a leitura do QR Code na caixinha antes de imprimir o lote.
