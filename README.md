# Minha Toulouse — JURIX 2026

Site estático e responsivo para acompanhar a viagem **Florianópolis → Toulouse**, de **5 a 13 de dezembro de 2026**, com a JURIX de **8 a 10 de dezembro**.

## O que está incluído

- **Visão geral:** viagem, conferência, orçamento, checklist e notas.
- **Roteiro diário:** horários sugeridos, trabalho de manhã, conferência e passeios; marcação de atividades realizadas.
- **Lugares:** atrações turísticas, lojas, cafés e opções LGBTQIA+, com fotos quando disponíveis, endereços, preços de referência e links para o Google Maps.
- **Lista de compras:** perfumes, vinis, roupas, cuidados para pele/corpo/cabelo, gastronomia e doces, com preços editáveis.
- **Orçamento:** voo, hotel, inscrição, extras, cotação do euro e registro dos gastos efetivos.
- **Checklist:** tarefas pré-viagem personalizáveis.
- **Backup:** exportação e importação de arquivo JSON.

## Como publicar no GitHub Pages

1. Crie um repositório no GitHub, por exemplo `minha-toulouse`.
2. Envie **todo o conteúdo desta pasta** para a raiz do repositório (arquivos `index.html`, `styles.css`, `app.js`, `manifest.webmanifest`, pasta `assets` e arquivo `.nojekyll`).
3. Abra **Settings → Pages** no repositório.
4. Em **Build and deployment**, escolha **Deploy from a branch**, a branch **main** e a pasta **/(root)**. Salve.
5. Seu endereço normalmente ficará como `https://SEU_USUARIO.github.io/minha-toulouse/`.
6. No celular, abra o endereço publicado e use **Adicionar à tela inicial** pelo navegador, se essa opção estiver disponível.

> Se o repositório se chamar `SEU_USUARIO.github.io`, o site normalmente será publicado na raiz, sem `/minha-toulouse/`.

## Como atualizar os dados

- Os dados são guardados em **localStorage**, no navegador e dispositivo em uso. Não são enviados ao GitHub nem sincronizados automaticamente entre aparelhos.
- Faça um **backup JSON** com o botão no site. Para acessar o mesmo progresso em outro navegador ou celular, importe esse arquivo.
- O navegador pode apagar localStorage ao limpar os dados do site ou no modo privativo.
- Alterar os arquivos no GitHub atualiza o *site*, mas **não** transporta o progresso entre dispositivos.

## Cuidados antes de usar

- A passagem TAP em torno de **R$ 9.000** foi tratada como **cotação**, não compra confirmada. Ida 05/12, chegada às 22h55; a volta prevista para 13/12 permanece a confirmar e pode chegar ao Brasil no dia 14.
- O hotel está planejado em **8 noites × € 125**; endereço, reserva e valor final precisam ser confirmados.
- A inscrição está em **€ 200**, conforme o planejamento fornecido.
- O câmbio padrão de **R$ 5,99 por euro** é apenas uma referência editável, não uma taxa em tempo real.
- Preços, programação, horários de visita e regras de entrada podem mudar. Confirme no site oficial antes de comprar.
- Fotos e fontes externas precisam de internet. As imagens utilizadas pertencem aos respectivos autores; veja os créditos e links no rodapé do site.

## Uso offline

Após a primeira visita ao endereço publicado em HTTPS, o site tenta armazenar os arquivos básicos para funcionar offline. Fotos de fontes externas e mapas exigem internet. Seus registros continuam apenas no navegador local, então faça backup JSON regularmente.

## Tecnologia

HTML, CSS e JavaScript sem frameworks e sem backend. Não requer Node, instalação ou build. Você pode abrir `index.html` localmente para visualizar; para o GitHub Pages, basta publicar os arquivos.


## Atualização: programação oficial da JURIX (07/12/2026)

- `programa-jurix.html`: novo guia da conferência, com horários de 8 a 10 de dezembro, endereços, links do Google Maps, recepção, jantar e destaque da apresentação de 10/12 às 14h35.
- `programa-oficial-jurix-2026.pdf`: cópia do programa fornecido pelo participante para consulta.
- `index.html` e `app.js`: roteiro integrado ao programa e atualizado nos dias 8–10.
- `sw.js`: cache renovado para que a atualização apareça no celular.

**Publicação:** substitua `index.html`, `app.js`, `sw.js`; adicione `programa-jurix.html` e `programa-oficial-jurix-2026.pdf`. Os demais arquivos podem permanecer.

**Nota:** endereços indicam os campi de referência. Sala exata da apresentação não consta no PDF do programa; confirmar no evento.
