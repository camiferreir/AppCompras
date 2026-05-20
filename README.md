# README - App Compras

## 📱 Sobre o Projeto

O **App Compras** é uma aplicação Android simples desenvolvida em Java que simula um sistema de compras de supermercado.

O usuário pode selecionar os produtos desejados através de caixas de seleção (`CheckBox`) e, ao clicar no botão de totalizar, o aplicativo calcula e exibe o valor total da compra.

---

## 🛒 Produtos Disponíveis

* Arroz — R$ 2,69
* Leite — R$ 5,00
* Carne — R$ 9,70
* Feijão — R$ 2,30
* Refrigerante Coca-Cola — R$ 2,00

---

## 🛠️ Componentes Utilizados

A aplicação utiliza os seguintes widgets:

* `TextView`
* `CheckBox`
* `Button`
* `AlertDialog`

---

## 📂 Estrutura da Aplicação

### Layout (`activity_compras.xml`)

O layout contém:

* Título da aplicação
* Lista de produtos utilizando `CheckBox`
* Botão para calcular o valor total

---

## 💻 Lógica do Aplicativo

No arquivo `ComprasActivity.java`:

1. O usuário seleciona os produtos desejados.
2. O sistema verifica quais `CheckBox` estão marcados.
3. Os valores dos produtos são somados.
4. O total da compra é exibido em um `AlertDialog`.

---

## 📌 Exemplo de Funcionamento

### Produtos selecionados:

* Arroz
* Leite
* Feijão

### Resultado:

* Total = R$ 9,99

---

## 🚀 Tecnologias Utilizadas

* Java
* Android Studio
* XML

---

## 👨‍💻 Autor

Projeto desenvolvido para fins de aprendizado em Desenvolvimento Mobile Android.
