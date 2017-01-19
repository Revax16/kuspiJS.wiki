## Entities / Entités

Entities are one of the main components of KuspiJS. You can add texture or animate them very easily. Collisions and Gravity can also be calculated by the library.

Les Entités sont une des principales parties de KuspiJS. Vous pouvez ajouter des textures ou les animer très facilement. Les collisions et la gravité peuvent aussi être calculé par la librairie.

### Create a new Entity / Créer une nouvelle Entité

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

### Texture / Animation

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

### Actions Detection / Détection d'action

You can detect some actions with the `<Entity>.on(action, callback())` function.

Name / Nom            | Example / Exemple                     | Description
--------------------- | ------------------------------------- | -----------------
click or mousedown    | `<Entity>.on('click', callback)`      | Fired when the mouse is pressed
mousemove             | `<Entity>.on('mousemove', callback)`  | Fired when the mouse is moving over the Entity
animationend          | `<Entity>.on('animationed', callback)`| Fired when the last sprite of the animation appeared

### Clone

With the function `<Entity>.clone()` you can clone another entity. The position and velocity of the new entity are set to 0, 0.

Avec la méthode `<Entity>.clone()` vous pouvez cloner un autre entité. La position et la vélocité de cette nouvelle entité sont mis à 0, 0.

### Collide detection / Détection des collisions

With the function `<Entity>.collide(arg)` you can detect collisions. You can detect if a side is colliding something or if the entity is colliding another. `arg` can be a string ('top', 'right', 'bottom', 'left') or an Entity object.

Avec la méthode `<Entity>.collide(arg)` vous pouvez détecter les collisions. Vous pouvez détecter si un des côtés touche une autre entité ou si l'entité touche en une autre. `arg` peut être une chaine de caractère ('top', 'right', 'bottom', 'left') ou un objet Entity.

