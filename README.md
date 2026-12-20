# Controle Financeiro (R Galvão Consultoria em Negócios)

App de controle financeiro da casa. Funciona direto no navegador e pode ser instalado no celular.
Não precisa de servidor, banco de dados nem conta em nenhum serviço: os dados ficam no próprio aparelho.

## O que tem no app
- Despesas por categoria e subcategoria, forma de pagamento (Pix, cartão, débito, dinheiro, boleto...).
- Parcelamentos com "3/48": ao marcar uma parcela como paga, a próxima abre sozinha. Categoria Veículo financiado.
- Status automático: a vencer, vence hoje, vencido (com os dias de atraso) e pago / não pago.
- Dashboard com rosca, pizza, barras, evolução de 6 meses e análise do período; filtros por dia, mês, ano e intervalo.
- Relatório em PDF com prévia, planilha Excel (com abas e gráficos), dashboard em HTML e backup.
- Senha do app por aparelho, histórico de quem editou, tema claro e escuro, logo R Galvão.

## Arquivos desta pasta (suba todos)
| Arquivo | Para que serve |
|---|---|
| `index.html` | O app inteiro |
| `lib/` | Bibliotecas de PDF e Excel (já incluídas, funciona sem internet) |
| `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png` | Instalação no celular, ícone com a logo e uso offline |
| `.nojekyll` | Impede o GitHub de alterar os arquivos |

## Atualizar o repositório no GitHub (pelo site)
1. Descompacte o zip. Você terá a pasta `controle-financeiro`.
2. Abra o seu repositório no github.com e toque em **Add file > Upload files**.
3. Arraste **o conteúdo** da pasta (os arquivos e a pasta `lib`), não a pasta em si. Se o seu sistema esconder arquivos que começam com ponto, o `.nojekyll` pode ficar de fora.
4. Escreva uma mensagem, como "Nova versão", e toque em **Commit changes**. Os arquivos com o mesmo nome são substituídos.
5. Na primeira vez: **Settings > Pages > Deploy from a branch**, branch `main`, pasta `/ (root)`, **Save**.
6. Em um ou dois minutos o app abre em `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/`.

## Atualizar pelo terminal
```
git clone https://github.com/SEU-USUARIO/NOME-DO-REPOSITORIO.git
cd NOME-DO-REPOSITORIO
# copie para cá o conteúdo desta pasta, substituindo os arquivos antigos
git add .
git commit -m "Nova versão"
git push
```

## Para o celular pegar a versão nova
Antes de subir uma nova versão, troque `cf-v1` por `cf-v2` (depois `cf-v3`...) no arquivo `sw.js`.
Sem isso, o celular pode continuar mostrando a versão antiga guardada.

## Instalar no celular
Android: menu do navegador, "Instalar app". iPhone: botão Compartilhar, "Adicionar à Tela de Início".

## Limites desta versão
- Os dados ficam só no navegador de cada aparelho. Use a aba **Backup** para guardar uma cópia e para levar os dados a outro aparelho
  (restaurar só acrescenta o que falta, não sobrescreve). Limpar os dados do navegador apaga os lançamentos: faça backup com frequência.
- Não há login nem lançamentos compartilhados em tempo real entre pessoas nesta versão. Isso existe na versão do Claude,
  que tem administrador, convite por código e uso simultâneo. A aba **Compartilhar** do app tem o botão que abre essa versão.
- A senha do app só protege a tela; ela não criptografa os dados guardados no aparelho. Se esquecer a senha, é preciso limpar os dados do navegador.
