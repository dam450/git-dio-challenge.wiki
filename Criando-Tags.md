## Criando Tags

O Git usa dois tipos de tags: **Leve** e **Anotada**.
Uma tag do tipo leve é muito parecida com um branch que não muda – Ela apenas aponta para um commit em especifico.

### Tags Anotadas
Criar uma tag anotada no Git é simples. A forma mais fácil é por especificar o parâmetro -a quando você executa o comando tag, -m define a mensagem da tag:

```
$ git tag -a v1.4 -m "my version 1.4"
$ git tag
v0.1
v1.3
v1.4
```

### Tags de Tipo Leve

Uma outra forma de submeter uma tag é usando o tipo leve. Isso é basicamente o checksum de commit armazenando em um arquivo – nenhuma outra informação é mantida. Para criar uma tag do tipo leve, não forneça as opções -a, -s, or -m:

```
$ git tag v1.4-lw
$ git tag
v0.1
v1.3
v1.4
v1.4-lw
v1.5
```

## Consultando Tags

Você pode ver os dados da tag juntamente com o commit onde ela foi realizada usando o comando git show:

```
$ git show v1.4
tag v1.4
Tagger: Ben Straub <ben@straub.cc>
Date:   Sat May 3 20:19:12 2014 -0700
```