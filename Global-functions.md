

### print(…)
Prints all arguments to the console.

### iff(cond, a, b)
Returns a if cond is true, otherwise returns b.

### vec(x, y, z, w)
Returns a new vector. All components are optional and default to zero.

### getForward(direction)
Converts direction, a number between 0 and 3 corresponding to a compass direction, to delta-x and delta-y values.

### getDirection(dx, dy)

### toLocal(ox, oy, facing, x, y)
Given original X and Y coordinates, facing, and new X and Y coordinates, returns delta X and delta Y values local to facing. For example, toLocal(1,2,0,3,5) returns (2,-3), the X and Y movement necessary for a party facing north to get from (1,2) to (3,5).

### delayedCall(receiver, delay, msg,...)
Executes receiver.msg method after delay in seconds. Accepts variable number of arguments.
Example:

`delayedCall("my_script", 1, "doSomething","argument1") `

### spawn(object, level, x, y, facing, elevation, [id])
Spawns a new object at given position on a dungeon level where x and y specify the x- and y-coordinates on the map and level is a level index. facing must be a number between 0 and 3 and it indicates the following directions: 0=north, 1=east, 2=south, 3=west. id parameter is optional. If given it must be an unique id in the context of the dungeon. If not given an unique id is automatically generated.

### findEntity(id)
Returns an entity with given name or nil if no such entity exists.

### hudPrint(text)
Prints a line of text to the text area at the bottom of the screen.

### setMouseItem(item)
Sets the given item as mouse item, or destroys the mouse item if item is nil.

### getMouseItem()
Returns the “mouse item”, the item attached to the mouse pointer. If there is no mouse item, nil is returned.

### playSound(sound)
Plays a sound effect. sound must be a name of a built-in or custom sound effect.

### playSoundAt(sound, level, x, y)
Plays a sound effect at given position. sound must be a name of a built-in or custom sound effect.

### rollDamage(power)
Returns a random amount of damage for an attack with given power.

### damageTile(level, x, y, direction, elevation, flags, damageType, power)
Damages all creatures including the party in a given tile. direction specifies the direction of the attack for projectiles or melee attacks (0=north, 1=east, 2=south, 3=west). damageType must be one of the following: “physical”, “fire”, “poison”, “cold”, “shock”. Damage is rolled individually for all creatures using the power as base value. See also DamageFlags.

### shootProjectile(projectile, level, x, y, direction, speed, gravity, velocityUp, offsetX, offsetY, offsetZ, attackPower, ignoreEntity, fragile, championOrdinal)
**DOESN'T WORK IN LOG2**

Shoots a projectile item. The parameters are:

* **projectile**: the name of the item to shoot.
* **level,x,y**: the initial position of the projectile in a level.
* **direction**: the shooting direction (0=north, 1=east, 2=south, 3=west).
* **speed**: the speed of the projectile (metres/second). Typical values around 10.
* **gravity**: the gravity force in y-direction. Typical values around 0.
* **velocityUp**: the initial velocity in y-direction. Typically set to 0.
* **offsetX,offsetY,offsetZ**: 3D offset in world space from the center of cell.
* **attackPower**: attack power of the projectile.
* **ignoreEntity**: the entity to be ignored for collisions (or nil if the entity should not ignore any collisions).
* **fragile**: a boolean flag, if set the projectile is destroyed on impact.
* **championOrdinal: a champion ordinal number, used for dealing experience points. This parameter is optional.

Asset Definitions

The following functions can be used in dungeon’s init.lua script to define new assets.

### defineAnimationEvent(desc)
Defines a new animation event. desc is a table with the following fields:

* **animation**:the name of animation file to attach animation event to. The filename must end with “.fbx”
* **event**:the animation event string, e.g. “footstep” or “attack”.
* **frame**:(optional) a frame number in the animation to attach the event to (one frame equals 1/30th of a second).
* **normalizedTime**:(optional) normalized time of the event in range 0-1 to be used instead of frame (0 = start of animation, 1 = end of animation).

### defineObject(desc)
Defines a new entity type or replaces an existing definition. desc is a table with the following fields:

* **name**:the name of the object to define or replace.
* **baseObject**:(optional) the name of the base object definition to clone.
* **components**:an array of components to add or override (see below).
* **placement**:placement of the object in the square:“floor”, “ceiling”, “wall” or “pillar”.
* **replacesWall**:(optional) a boolean, if true the object removes an existing wall object when spawned.
* **replacesFloor**:(optional) a boolean, if true the object removes an existing floor object when spawned.
* **replacesCeiling**:(optional) a boolean, if true the object removes an existing ceiling object when spawned.
* **editorIcon**:index of the icon in Dungeon Editor.
* **automapTile**:(optional) automap tile type: “ground”, “grassy_ground”, “water”, “wall”, “rocky_wall”, “trees” or “chasm”.
* **automapIcon**:(optional) icon index in automap icon sheet.

The components field should contain a list of components to be added or replaced in the base object class. Each component has a class and a name. The name of a component is by default its class in lower case. Each component have the following fields:

* **class**:the class name of the component without the “Component” part. E.g. “Model”.
* **name**:(optional) the name of the component. Convention is to use lower case names.
* **enabled**:(optional) the initial enabled state of the component (default is true).
* **xyz**:(optional) sets the xyz property of the component by calling setXyz() method of the component. Any setter that receives a single parameters can be called using this mechanism.
* **onXyz**:(optional) adds the xyz hook to the component.

See component classes for details on properties and hooks supported by various components.

### defineSound(desc)
Defines a new sound or replaces an existing sound definition. The samples used need to be 16bit 44100Hz .wav-files. desc is a table with the following fields:

* **name**:the name of the sound to define or replace.
* **filename**:the filename of the sample in wave format. The filename must be a valid asset reference ending with “.wav”. Optionally the filename may be a table containing multiple filenames for random sound variations.
* **loop**:a boolean which turns on and off looping.
* **volume**:a number between 0 and 1 which controls the amplitude of the sound.
* **minDistance**:the minimum distance in squares for sound falloff. The sound plays at max volume if it is closer than min distance to the listener.
* **maxDistance**:the maximum distance in squares for sound falloff. The sound is not audible after max distance.

### defineParticleSystem(desc)
Defines a new particle system or replaces an existing particle system definition. desc is a table with the following fields:

* **name**:the name of the particle system to define or replace.
* **emitters**:a table of emitter descriptors. See below.

An emitter descriptor is a table which contains the parameters for a particle emitter. The following parameters are supported:

* **emitterShape**:type of the emitter, either “BoxShape” (default) or “MeshShape”.
* **emissionRate**:number of particles to emit per second.
* **emissionTime**:duration of emission in seconds. If set to zero, emission time is infinite.
* **maxParticles**:maximum number of active particles. Sensible values are between 100 and 1000.
* **spawnBurst**:if enabled maximum number of particles are emitted in a single burst when the particle system is started.
* **boxMin**:a 3D vector defining the minimum extents for particle emission.
* **boxMax**:a 3D vector defining the maximum extents for particle emission.
* **sprayAngle**:a table whose first and second elements set the minimum and maximum spraying angle in degrees.
* **velocity**:a table whose first and second elements set the minimum and maximum velocity in units per second.
* **size**:a table whose first and second elements set the minimum and maximum size for for emitted particles.
* **lifeTime**:a table whose first and second elements set the minimum and maximum lifetime for emitted particles.
* **texture**:a valid texture asset reference. The texture may contain multiple frames laid out on a grid.
* **frameSize**:(optional) pixel size of a frame in the particle animation sequence. Typically 32 or 64.
* **frameCount**:(optional) total number of frames in the particle animation sequence.
* **frameRate**:(optional) frame rate of the particle animation sequence.
* **color0**:a table containing R,G,B values in range 0-1 for initial particle color.
* **color1,color2,color3**:(optional) particle color sequence. These parameters have no effect if colorAnimation is not enabled.
* **colorAnimation**:a boolean which enables particle color animation.
* **opacity**:particle opacity value between 0 and 1.
* **fadeIn**:particle’s fade in time in seconds.
* **fadeOut**:particle’s fade out time in seconds.
* **gravity**:a 3D gravity vector.
* **airResistance**:air resistance parameter. Sensible values are between 0 and 10.
* **rotationSpeed**:rotation speed of particles in degrees.
* **randomInitialRotation**:a boolean flag, if enabled particles’ initial rotation angle is randomized.
* **blendMode**:blending mode for particle rendering. Must be either “Additive” or “Translucent”.
* **objectSpace**:a boolean flag, if enabled particles are emitted to object space rather than world space.
* **clampToGroundPlane**:a boolean flag, if enabled particles collide against the ground.
* **depthBias**:depth bias value in world space units.

### defineRace(desc)
Defines a new race or replaces an existing race definition. desc is a table with the following fields:

* **name**:the name of the race to define or replace.
* **uiName**:the name of the race displayed to the user.
* **inventoryBackground**:filename of the background texture in character sheet.

A champion automatically gains the trait with the same name as his race.

### defineCharClass(desc)
Defines a new character class or replaces an existing class definition. desc is a table with the following fields:

* **name**:the name of the race to define or replace.
* **uiName**:the name of the race displayed to the user.
* **traits**:(optional) list of extra traits provided by the character class.
* **skillPoints**:(optional) number of skill points received at first level (default is 2).

A champion automatically gains the trait with the same name as his character class.

### defineSkill(desc)
Defines a new skill or replaces an existing skill definition. desc is a table with the following fields:

* **name**:the name of the skill to define or replace.
* **uiName**:the name of the skill displayed to the user.
* **priority**:sorting priority for UI. Built-in skills have priorities 10,20,30,…
* **icon**:icon index in the skill texture atlas.
* **iconAtlas**:(optional) filename of the icon atlas. Icons are 75×75 and the width and height of the atlas must be multiple of icon size.
* **description**:textual description of the skill.
* **gameEffect**:(optional) textual description of the game effect provided by the skill.
* **traits**:(optional) a table of new traits gained when progressing in the skill. For example, { [3] = “pack_mule” }.
* **onRecomputeStats(champion, skillLevel)**:(optional) a hook for modifying champion’s attributes based on skill level. champion:addStatModifier() can be called from inside the hook.
* **onComputeAccuracy(champion, weapon, attack, attackType, skillLevel)**:(optional) a hook for modifying accuracy of an attack. The function should return an accuracy modifier.
* **onComputeCritChance(champion, weapon, attack, attackType, skillLevel)**:(optional) a hook for modifying critical hit chance of an attack. The function should return a critical hit modifier.

### defineTrait(desc)
Traits work almost exactly like skills except they are on/off rather than having a level. See defineSkill() for a list of supported fields. The following additional fields are supported for traits:

* **charGen**:(optional) a boolean, if set the trait can be chosen at character creation.
* **requiredRace**:(optional) the name of the race for racial traits.
* **hidden**:(optional) a boolean, if set the trait is not shown in Traits tab.

### defineMaterial(desc)
Defines a new material or replaces an existing material definition. desc is a table with the following fields:

* **name**:the name of the material to define or replace.
* **shader**:(optional) name of the built-in shader.
* **diffuseMap**:(optional) the filename of the diffuse texture. The filename must be valid asset reference ending with “.tga”. If no texture is specified a built-in white texture is used.
* **specularMap**:(optional) the filename of the specular texture. The filename must be valid asset reference ending with “.tga”. If no texture is specified a built-in white texture is used.
* **normalMap**:(optional) the filename of the normal map. The filename must be valid asset reference ending with “.tga”. If no texture is specified normal mapping is turned off.
* **doubleSided**:(optional) a boolean specifying whether the surface using the material can be seen from both sides.
* **lighting**:(optional) a boolean which turns on and off dynamic lighting.
* **castShadow**:(optional) a boolean which turns on and off shadow casting.
* **ambientOcclusion**:(optional) a boolean which turns on and off ambient occlusion.
* **alphaTest**:(optional) a boolean which turns on and off alpha testing.
* **blendMode**:(optional) the alpha blending mode, must be one of the following: “Opaque”, “Translucent”, “Additive”, “Modulative”.
* **textureAddressMode**:(optional) texture addressing mode:”Wrap”, “Clamp”, “WrapU_ClampV_WrapW”, “ClampU_WrapV_WrapW”, “WrapU_ClampV_ClampW” or “ClampU_WrapV_ClampW”.
* **glossiness**:(optional) the glossiness parameter for specular lighting. Typical values range between 1 and 100.
* **depthBias**:(optional) depth bias value. It is recommended to set this always to zero.
* **onUpdate(material, time)**:(optional) hook to be called every frame. It can be used to animate materials.

### defineSpell(desc)
Defines a new spell or replaces an existing spell. desc is a table with the following fields:

* **name**:the name of the spell to define.
* **uiName**:the name shown to the user (e.g. in spell scrolls).
* **skill**:the name of the skill used to cast the spell.
* **requirements**:the requirements for this spell, e.g. { “concentration”, 3 }.
* **gesture**:a numeric value encoding the spell gesture (see below).
* **manaCost**:number of mana points to spend when casting the spell.
* **icon**:index of the skill icon in Traits tab.
* **iconAtlas**:(optional) filename of the icon atlas. Icons are 75×75 and the width and height of the atlas must be multiple of icon size.
* **spellIcon**:index of the spell preview icon in rune panel.
* **spellIconAtlas**:(optional) filename of the spell icon atlas. Spell icons are 50×50 and the width and height of the atlas must be multiple of icon size.
* **description**:textual description of the spell.
* **onCast(champion, x, y, direction, elevation, skillLevel)**:built-in spell function name or a custom spell function.

Spell gestures are encoded into numeric values. Each digit in the number corresponds to a rune. The available runes are: 1 = Fire, 2 = Life, 3 = Air, 4 = Spirituality, 5 = Balance, 6 = Physicality, 7 = Earth, 8 = Death, 9 = Water. For example, 1236 would be the gesture of the Fireball spell.

### defineRecipe(desc)
Defines a new potion recipe or replases an existing recipe. desc is a table with the following fields:

* **name**:the name of the potion recipe to define or replace.
* **level**:Alchemy skill level needed to craft the potion.
* **ingredients**:a number describing the ingredients.

Ingredients are encoded into numeric value. Each digit in the number corresponds to an herb. The available herbs are: 1 = Blooddrop Cap, 2 = Etherweed, 3 = Mudwort, 4 = Falconskyre, 5 = Blackmoss, 6 = Crystal Flower. For example, 115 would translate to a recipe with two Blooddrop Caps and one Blackmoss.

### defineTile(desc)
Defines a new tile for Dungeon Editor or replases an existing definition. desc is a table with the following fields:

* **name**:the name of the tile to define or replace.
* **editorIcon**:index of the icon in Dungeon Editor tile atlas.
* **color**:(optional) color of the editor icon, e.g. {255,255,255,255} is solid white.
* **randomFloorFacing**:(optional) a boolean, when true facing of spawned floor objects will be randomized.
* **solid**:(optional) a boolean, if true the square is solid wall.
* **diggable**:(optional) a boolean, if true the square can be digged.
* **underwater**:(optional) a boolean, if true the square is under water.
* **heightmapMaterial**:(optional) material name for heightmap building.
* **heightmapMaterialPriority**:(optional) priority for heightmap material blending. Higher priority materials blends over low priority materials.
* **builder**:(optional) type of geometry builder, “dungeon” or “mine”.
* **floor**:(optional) a table of floor object names and their relative probabilities. See below.
* **wall**:(optional) a table of wall object names and their relative probabilities. See below.
* **pillar**:(optional) a table of pillar object names and their relative probabilities. See below.
* **centerPillar**:(optional) a table of pillar object names to be placed in the center of cells and their relative probabilities for mine builder. See below.
* **ceiling**:(optional) a table of ceiling object names and their relative probabilities. See below.
* **ceilingShaft**:(optional) the name of the object automatically spawned if there’s a pit above.
* **ceilingEdgeVariations**:(optional) a boolean, if set ceiling objects use 16 different variations for all possible configurations of adjacent tiles. A bitmask _XXXX will be appended to ceiling object name, where each bit is either 0 (adjancent tile is empty space) or 1 (adjacent tile is solid).
* **automapTile**:(optional) the name of the automap tile: “ground”, “grassy_ground”, “water”, “wall”, “rocky_wall”, “trees” or “chasm”
* **moveSound**:(optional) the name of sound played when the party walks on the tile.

The tables referred above contain lists of objects and their probabilities that are used to randomly pick up pieces for generating the levels. At every odd table index there must be a valid object name. At every even table index there must be a number that indicates the relative probability of the object.

For example, the following would generate a wall drain approximately every 50th generated wall: