## Sample Code / Exemple

```javascript
Kuspi(function (kuspi) {
    // We set the view
    kuspi.setView();
    // Method called 1 time
    kuspi.setup = function () {
        // We create an Entity
        e = new kuspi.Entity();
        // And add an animation to it
        e.anim('texture:animation');
    }
    // Method called at each refresh
    kuspi.update = function () {
        // We render the entity
        kuspi.renderer(e);
    }
    // We add a texture
    new kuspi.Texture({
        name:'texture',
        src:'./v1/img/blood.png',
        sprites:{
            s1:{ pos:KUSPI.vector(0, 0), height:200, width:200 }
        },
        anim:{ animation:['s1'] }
    });
});
```

## New Application / Nouvelle Application

An application is created when we pass a callback to the function `Kuspi()`. KuspiJS will load all the components to help you create your app. All functions are bound to a variable to prevent polluting your code. You can now call `myVar.setView()` to append the canvas and set the view.

Une application est créer quand nous passons un callback à la méthode `Kuspi()`. KuspiJS va alors charger les modules pour vous aidez à créer votre application. Toute les méthodes sont disponible dans une variable, ce qui évite de polluer votre code. Vous pouvez maintenant appeler la méthode `maVar.setView()` pour ajouter le canvas et mettre en place la vue.
```javascript
Kuspi(function ( k ) {
    k.setView();
});
```

## Entities / Entités

Entities are one of the main components of KuspiJS. You can add texture or animate them very easily. Collisions and Gravity can also be calculated by the library.

Les Entités sont une des principales parties de KuspiJS. Vous pouvez ajouter des textures ou les animer très facilement. Les collisions et la gravité peuvent aussi être calculé par la librairie.

Create a new Entity / Créer une nouvelle Entité

```javascript
Kuspi(function ( k ) {
    k.setView();
    entity = new k.Entity();
});
```

You can also add some parameters to define it. / Vous pouvez aussi ajouter certains paramètre pour la définir.

```javascript
Kuspi(function ( k ) {
    k.setView();
    entity = new k.Entity('myEntityName', {
        pos: k.vector(0, 0),
        width:30,
        height:30,
        anchor:k.vector(0, 0),
        degree:0,             // You can also define radian / Vous pouvez aussi définir radian
        radian:0,             // If you prefer use radian insted of degree / Si vous préférez utiliser les radians plutôt que les degrées
        gravity:true,
        collision:true
    });
});
```

You can add an animation or a texture with the function `<Entity>.anim('texture:animation', fps)`. See Texture for more information about texture.

Vous pouvez ajouter une animation ou une texture avec la méthode `<Entity>.anim('texture:animation', fps)`. Voir Texture pour plus d'information sur les textures.

```javascript
Kuspi(function ( k ) {
    k.setView();
    entity = new k.Entity('myEntityName');
    entity.anim('texture:animaton', 8);
});
```

## Containers / Conteneurs

Containers are also a main component of KuspiJS. They can store Entities and render them very easly.

Les Conteneurs sont aussi des éléments importants de KuspiJS. Ils peuvent stocker des Entités et les rendrent très simplement.

Create a new Container / Créer un nouveau Conteneur

```javascript
Kuspi(function ( k ) {
    k.setView();
    container = new k.Container();
});
```

You can add an Entity very easily with the function `<Container>.append(<Entity>)`.

Vous pouvez ajouter une Entité très facilement avec la méthode `<Conteneur>.append(<Entité>)`.

```javascript
Kuspi(function ( k ) {
    k.setView();
    container = new k.Container();
    entity = new k.Entity();

    container.append(entity);
});
```

## Others / Autres

### Vector Object / Objet Vecteur

It represents a two-dimensional vector. The data store is an `x` and a `y`. You can use functions to add, substring, multiply, and divide.

Cela représente un vecteur à deux dimention. Les données stocké sont un `x`et un `y`. Vous pouvez aussi utiliser des méthodes pour ajouter, soustraire, multiplier et diviser.

Usage / Utilisation

```javascript
Kuspi(function ( k ) {
    var vec = k.vector(1, 1); // => x:1, y:1
    vec.add(2, 3.5);  // => x:3, y:4.5
    vec.sub(1, 0.5);  // => x:2, y:4
    vec.mult(2, 2);   // => x:2, y:1
    vec.div(2, 2);    // => x:1, y:0.5
});
```

### Inputs / Entrées

Return `true` if the asked input is triggered / Retourne `true` si l'entrée demandé est déclanché

#### KEY

Usage / Utilisation

```javascript
Kuspi(function ( k ) {
    k.inputs.KEY(keyCode); // => Return true when the key with the keyCode is pressed / Retourne vrai quand la touche avec le keyCode est enfoncé
});
```