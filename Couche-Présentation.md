C'est ici, où la logique liée avec les vues et les animations se produit. Il n'utilise pas plus qu'un Model View Presenter (MVP à partir de maintenant), mais vous pouvez utiliser n'importe quel autre modèle comme MVC ou MVVM. Je n'entrerai pas dans les détails, mais ici les fragments et les activités ne sont que des vues, il n'y a pas de logique à l'intérieur d'eux autre que la logique de l'interface utilisateur, et c'est là que toutes les choses de rendu a lieu.

Les présentateurs de cette couche sont composés avec des interacteurs (cas d'utilisation - "Use Cases") qui effectuent le travail dans un nouveau thread en dehors du thread d'interface utilisateur principal android et reviennent en utilisant un rappel avec les données qui seront rendues dans la vue.

<p align="center">
<img  src="https://fernandocejas.com/assets/migrated/clean_architecture_mvp.png" alt="MVP Schema"/>
</p>