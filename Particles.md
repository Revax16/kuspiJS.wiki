## Particles / Particules

KuspiJS include a particle system. You can use simply by creating a particle emitter via `new myVar.particleEmitter(name, arg)`.

KuspiJS possède un Système de Particule. Vous pouvez l'utiliser simplement en créant un émetteur de particule via `new maVar.particleEmitter(nom, arg)`.

Parameters / Paramètres

Name / Nom | Type / Type       | Default / Défaut | Description
---------- | ----------------- | ---------------- | -----------
`arg.name`| String | undefined | Name of the emitter / Nom de l'émetteur
`arg.pos` | Vector Object | KUSPI.vector(0, 0) | Position of the emitter / Postion de l'émetteur
`arg.width` | Number | 100 | Width of the emitter / Largeur de l'émetteur
`arg.height` | Number | 0 | Height of the emitter / Hauteur de l'émetteur
`arg.particles` | Object | - | See the second table / Voir le second tableau

Parameters of `arg.particles`. / Paramètres de `arg.particles`.

Name / Nom | Type / Type       | Default / Défaut | Description
---------- | ----------------- | ---------------- | -----------
`max` | Number | 300 | Maximum amount of particles to show on the screen at the same time / Nombre maximum de particules à être montré à l'écran en même temps
`duration` | Number | 200 | Number of frames before the particle is deleted / Nombre de frame avant que la particule soit supprimé
`texture` | String | null | Texture of each particles / Texture de chaque particules
`perFrame` | Number | 1 | Number of particles to generate at each frame / Nombre de particules à générer lors que chaque frame
`vel` | Vector Object | KUSPI.vector(KUSPI.random(-.5, .5), KUSPI.random(-0.5, -2)) | Velocity of each particle / Vélocité de chaque particule
`width` | Number | 15 | Width of each particle / Largeur de chaque particule
`height` | Number | 15 | Height of each particle / Hauteur de chaque particule

### Sample Code / Exemple

```javascript
new kuspi.ParticleEmitter({
    name:'Particle Emitter',
    pos:kuspi.vector(160, 390),
    width:100,
    height:0,
    particles:{
        max:300,
        duration:200,
        texture:null,
        perFrame:1,
        vel:KUSPI.vector(KUSPI.random(-.5, .5), KUSPI.random(-0.5, -2)),
        width:5,
        height:5
    }
});
```