# Casos de uso

## 1 Diagrama de caso de uso

![Diagrama de caso de uso](https://github.com/sant0sl/MeuEmpregado/blob/master/MeuEmpregadoP/doc/Diagrama%20de%20Casos%20de%20Uso.jpg)


## 2 Especificação de caso de uso

## 2.1 Caso de uso 01 - Realizar cadastro

2.1.1 Atores

* Usuário(Empregado)

2.1.2 Pré-condições

2.1.3 Fluxo principal

1. Usuário - Informar dados pessoais
2. Usuário - Informar dados de endereços
3. Usuário - Inserir e-mail e senha
4. Usuário - Seleciona o botão Criar Conta
5. Sistema - Verifica dados
6. Sistema - Salva dados no banco
7. Sistema - Redireciona para página de login

2.1.4 Fluxo alternativos

2.3.4.1 Dados inválidos

5...
6. Sistema - Informa ao usuário que existe dados inválidos
7. Usuário - Alterar dados inválidos
8. Sistema - Salva dados no banco
9. Sistema - Redireciona para página de login

2.1.5 Validações e restrições

* Preencher todos os campos obrigatórios;

2.1.6 Protótipo de tela

![Protótipo de tela - Realizar cadastro](https://github.com/sant0sl/MeuEmpregado/blob/master/MeuEmpregadoP/doc/Realizar%20Cadastro%20Empregado.png)


## 2.2 Caso de uso 02 - Efetuar login

2.2.1 Atores

* Usuário(Empregado)

2.2.2 Pré-condições

* Possuir cadastro no sistema

2.2.3 Fluxo principal

2.2.4 Fluxo alternativos

2.2.5 Validações e estrições

2.2.6 Protótipo de tela

![Protótipo de tela - Efetuar login ](#)


## 2.3 Caso de uso 03 - Alterar dados

2.3.1 Atores

* Usuário(Empregado)

2.3.2 Pré-condições

* Efetuar login

2.3.3 Fluxo principal

_1. Usuário - Alterar dados necessários_
_2. Usuário - Seleciona o botão Alterar dados_
_3. Sistema - Verifica dados_
_4. Sistema - Salva dados no banco_

2.3.4 Fluxo alternativos

2.3.4.1 Dados inválidos

_3..._
_4. Sistema - Informa ao usuário que existe dados inválidos_
_5. Usuário - Alterar dados inválidos_
_6. Usuário - Seleciona o botão Alterar dados_
_7. Sistema - Verifica dados_
_8. Sistema - Salva dados no banco_

2.3.5 Validações e restrições

* Preencher todos os campos obrigatórios;
* Verificar se o e-mail informado já está cadastrado;

2.3.6 Protótipo de tela

![Protótipo de tela - Alterar dados ](https://github.com/sant0sl/MeuEmpregado_LeoEDaniel/blob/master/MeuEmpregado/doc/prototipos/Alterar%20Dados.png)


## 2.4 Caso de uso 04 - Pesquisar empregados

2.4.1 Atores

* Usuário(Empregado)

2.4.2 Pré-condições

* Efetuar login

2.4.3 Fluxo principal

_1. Usuário - Informa parâmetro de pesquisa_
_2. Sistema - Realiza busca no banco utilizando o parâmetro informado_
_3. Sistema - Apresenta empregados encontrados_
_4. Usuário - Seleciona empregado desejado_

2.4.4 Fluxo alternativos

2.4.5 Validações e restrições

2.4.6 Protótipo de tela

![Protótipo de tela - Pesquisar empregados ](https://github.com/sant0sl/MeuEmpregado_LeoEDaniel/blob/master/MeuEmpregado/doc/prototipos/Pesquisar%20Empregado.png)


## 2.4 Caso de uso 05 - Exibir empregado

2.4.1 Atores

* Usuário

2.4.2 Pré-condições

* Efetuar login

2.4.3 Fluxo principal

_1. Usuário - Seleciona o botão Voltar_
_2. Sistema - Redireciona para página de login_

2.4.4 Fluxo alternativos

2.4.5 Validações e restrições

2.4.6 Protótipo de tela

![Prototipo de tela - Exibir empregado](https://github.com/sant0sl/MeuEmpregado_LeoEDaniel/blob/master/MeuEmpregado/doc/prototipos/Exibir%20empregado.png)