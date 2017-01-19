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

## Render / Rendre

To render a scene, use the function `myVar.renderer([entities|containers]);`.

Pour rendre une scene, utilise la méthode `maVar.render([entités|conteneurs]);`.

```javascript
Kuspi(function ( k ) {
    k.setView();
    function setup () {
        entity = new k.Entity('myEntity');
        entity2 = new k.Entity('myEntity2');
    }
    function update () {
        // If you want to render only one element or container / Si vous voulez rendre seulement un élément ou conteneur
        k.renderer(entity);
        // Use this if you want to render multiple elements or containers / Si vous voulez rendre plus d'un éléments ou conteneurs
        k.renderer([entity, entity2]);
    }
});
```

## Entities / Entités

Entities are one of the main components of KuspiJS. You can add texture or animate them very easily. Collisions and Gravity can also be calculated by the library.

Les Entités sont une des principales parties de KuspiJS. Vous pouvez ajouter des textures ou les animer très facilement. Les collisions et la gravité peuvent aussi être calculé par la librairie.

Create a new Entity / Créer une nouvelle Entité

```javascript
Kuspi(function ( k ) {
    k.setView();
    function setup () {
        entity = new k.Entity();
    }
});
```

You can also add some parameters to define it. / Vous pouvez aussi ajouter certains paramètre pour la définir.

```javascript
Kuspi(function ( k ) {
    k.setView();
    function setup () {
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
    }
});
```

You can add an animation or a texture with the function `<Entity>.anim('texture:animation', fps)`. See Texture for more information about texture.

Vous pouvez ajouter une animation ou une texture avec la méthode `<Entity>.anim('texture:animation', fps)`. Voir Texture pour plus d'information sur les textures.

```javascript
Kuspi(function ( k ) {
    k.setView();
    function setup () {
        entity = new k.Entity('myEntityName');
        entity.anim('texture:animaton', 8);
    }
});
```

You can detect some actions with the `<Entity>.on(action, callback())` function.

Name / Nom            | Example / Exemple                     | Description
--------------------- | ------------------------------------- | -----------------
click or mousedown    | `<Entity>.on('click', callback)`      | Fired when the mouse is pressed
mousemove             | `<Entity>.on('mousemove', callback)`  | Fired when the mouse is moving over the Entity
animationend          | `<Entity>.on('animationed', callback)`| Fired when the last sprite of the animation appeared

## Containers / Conteneurs

Containers are also a main component of KuspiJS. They can store Entities and render them very easily.

Les Conteneurs sont aussi des éléments importants de KuspiJS. Ils peuvent stocker des Entités et les rendrent très simplement.

Create a new Container / Créer un nouveau Conteneur

```javascript
Kuspi(function ( k ) {
    k.setView();
    function setup () {
        container = new k.Container();
    }
});
```

You can add an Entity very easily with the function `<Container>.append(<Entity>)`.

Vous pouvez ajouter une Entité très facilement avec la méthode `<Conteneur>.append(<Entité>)`.

```javascript
Kuspi(function ( k ) {
    k.setView();
    function setup () {
        container = new k.Container();
        entity = new k.Entity();

        container.append(entity);
    }
});
```

## Texture

With this function, you can add and load and manage your textures. You can also create animation very easily with a single image / sprites.

Avec cette fonction, vous pouvez ajouter, charger et gerer vos textures. Vous pouvez aussi créer des animations très facilement avec un seul image / sprites.

Load a texture and create sprites / Charger une texture et créer des sprites

```javascript
Kuspi(function ( k ) {
    k.setView();
    function setup () {
        entity = new k.Entity();
    }
    
    new kuspi.Texture({
        name:'myTexture',
        src:'./v1/img/img.png',
        sprites:{
            s1:{ pos:KUSPI.vector(0, 0), height:200, width:200 },
            s2:{ pos:KUSPI.vector(200, 0), height:200, width:200 },
            s3:{ pos:KUSPI.vector(400, 0), height:200, width:200 },
            s4:{ pos:KUSPI.vector(600, 0), height:200, width:200 }
        },
        anim:{ myAnimation:['s1', 's2', 's3', 's4'] }
    });
});
```

Use a texture is very simple. We have to use the `.anim('name:animation', fps)` function on an entity to add the texture to the Entity.

Utilisé une texture est très simple. Nous avons a utilisé la méthode `.anim('nom:animation', fps)` sur une entité pour ajouter la texture à celle-ci.

```javascript
Kuspi(function ( k ) {
    k.setView();
    function setup () {
        entity = new k.Entity();
        entity.anim('myTexture:myAnimation', 4);
    }
    
    new kuspi.Texture({
        name:'myTexture',
        src:'./v1/img/img.png',
        sprites:{
            s1:{ pos:KUSPI.vector(0, 0), height:200, width:200 },
            s2:{ pos:KUSPI.vector(200, 0), height:200, width:200 },
            s3:{ pos:KUSPI.vector(400, 0), height:200, width:200 },
            s4:{ pos:KUSPI.vector(600, 0), height:200, width:200 }
        },
        anim:{ myAnimation:['s1', 's2', 's3', 's4'] }
    });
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
    vec.mult(2, 2);   // => x:2, y:1
    vec.div(2, 2);    // => x:1, y:0.5
});
```

### Random

Return a value between the 2 specified

Retourne une valeur entre les 2 spécifié

Usage / Utilisation

```javascript
Kuspi(function ( k ) {
    var random = k.random(0, 5); // => Return a number between 0 and 5 / Retourne un chiffre entre 0 et 5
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