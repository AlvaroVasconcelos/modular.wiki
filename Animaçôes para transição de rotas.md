## Animaçôes para Transição de Rotas

Você pode escolher qual tipo de animação deseja setando o parametro **transition** do Router usando o enum **TransitionType**.

```dart
Router("/product", 
        module: AdminModule(),
        transition: TransitionType.fadeIn), //use para mudar a transição
```

Se usar o transition em um módulo, todas as rotas desse módulo herdarão essa animação de transição.
