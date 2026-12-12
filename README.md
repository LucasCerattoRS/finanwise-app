# FinanWise · finanças pessoais offline

App de finanças pessoais para **computador (Linux e Windows) e celular**. Funciona **sem conta e sem internet**: os dados ficam com você, num arquivo que pode até viajar no pendrive. Nasceu como reconstrução, em código, de uma planilha de controle financeiro que eu usava.

> Este repositório é uma **vitrine**: descrição e telas do projeto. O código fica num repositório privado.
> Uma versão anterior do código está aberta em [finan](https://github.com/LucasCerattoRS/finan).

<p>
  <img src="prints/noturno-celular.png" width="190" alt="Início, visual Azul noturno">
  <img src="prints/biblioteca-celular.png" width="190" alt="Início, visual Biblioteca">
  <img src="prints/revista-celular.png" width="190" alt="Início, visual Revista">
  <img src="prints/seletor-de-visual.png" width="190" alt="Seletor de visual">
</p>

## O que ele faz

- **Início**: dinheiro em conta, entradas e saídas da semana e do mês, gastos por categoria e faturas a pagar.
- **Lançar**: um formulário só para saída, entrada ou compra no cartão, com sugestão de categoria.
- **Importar extrato** (.ofx ou .csv): categoriza sozinho por regras, marca o que já existe e só grava o que você confirmar.
- **Cartões e parcelas**: faturas do mês, próximas faturas e parcelas em aberto; a soma das parcelas sempre fecha o valor da compra.
- **Metas, reservas e investimentos**, com cotação ao vivo opcional do Bitcoin e do dólar (plugin).
- **Transferências entre contas próprias** ficam fora de entradas e saídas, para não contar em dobro.
- **Visuais**: o Início tem 11 visuais e várias paletas de cor, escolhidos no próprio aparelho.

<img src="prints/visuais.png" alt="Os visuais do Início">

## Como é feito

- Electron no computador e PWA no celular, com o mesmo código.
- Núcleo de regras em JavaScript puro, separado da interface e coberto por centenas de testes.
- Dinheiro calculado em centavos, sem erro de arredondamento.
- Backup criptografado (AES-256-GCM) e sincronização entre máquinas pelo Git.

## No computador

<img src="prints/noturno-desktop.png" alt="Início no computador, visual Azul noturno">

Prints gerados com **dados fictícios** pelo próprio script de telas do projeto. Versão de dezembro de 2026.

Feito por [Lucas Ceratto Dagnese](https://lucascerattors.github.io).
