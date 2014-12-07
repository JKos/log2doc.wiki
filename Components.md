### AmmoItemComponent (Component)

Makes an item ammo for missile or firearm attack. The ammo types must match in the Ammo component and the attack component.

* AmmoItemComponent:getAmmoType() 	Get ammunition type which must match with weapon’s ammo type
* AmmoItemComponent:getAttackPower() 	Get damage bonus to weapon’s base damage
* AmmoItemComponent:setAmmoType(string) 	Set ammunition type which must match with weapon’s ammo type
* AmmoItemComponent:setAttackPower(number) 	Set damage bonus to weapon’s base damage

### AnimationComponent (Component)

Adds animations to the 3D model attached to the same GameObject. The GameObject must have a Model component.

* AnimationComponent:crossfade(name, length) 	
* AnimationComponent:getCurrentLevelOnly() 	Get whether animation component is updated only when party is on the same level
* AnimationComponent:getLoop() 	Get looping for initial animation
* AnimationComponent:getMaxUpdateDistance() 	Get max update distance in squares
* AnimationComponent:getPlayOnInit() 	Get name of the initial animation to be played when the object is spawned
* AnimationComponent:play(name) 	
* AnimationComponent:sample() 	
* AnimationComponent:setCurrentLevelOnly(boolean) 	Set whether animation component is updated only when party is on the same level
* AnimationComponent:setLoop(boolean) 	Set looping for initial animation
* AnimationComponent:setMaxUpdateDistance(number) 	Set max update distance in squares
* AnimationComponent:setPlayOnInit(string) 	Set name of the initial animation to be played when the object is spawned
* AnimationComponent:stop() 	
* AnimationComponent.onAnimationEvent(self, event) 	

### BeaconFurnaceControllerComponent (Component)

Implements the behavior of altars in Elemental Shrines. The name of the class is weird because of historical reasons.
* **:getElement()** 	
* **:setElement(string)** 	

### BlastComponent (Component)

Spawns objects in 2 square radius area. Used to implement Magma Golem’s flame wave attack.
* **:getDelay()** 	
* **:getEffect()** 	
* **:setDelay(number)** 	
* **:setEffect(string)** 	

### BlindedMonsterComponent (Component)

### BombItemComponent (Component)

Makes a thrown item explode when it hits something.
* **:getBombPower()** 	
* **:getBombType()** 	
* **:setBombPower(number)** 	
* **:setBombType(string)** 	

### BossFightComponent (Component)

Implements boss fights. When activated, bossfight music starts and a progress bar is displayed at the top of the screen. The boss fight ends automatically when all monsters taking part in it are destroyed or it can be manually deactivated.
* **:activate()** 	
* **:addMonster(monster)** 	
* **:deactivate()** 	
* **:getAchievement()** 	
* **:getAutoDeactivate()** 	
* **:getBossName()** 	
* **:getMusic()** 	
* **:recomputeTotal()** 	
* **:removeMonster(monster)** 	
* **:setAchievement(string)** 	
* **:setAutoDeactivate(boolean)** 	
* **:setBossName(string)** 	
* **:setMusic(string)** 	

### BrainComponent (Component)

Base-class for all monster brains. You can either use one of the built in brains (e.g. TurleBrain) or implement a custom onThink hook. When the monster is ready to perform a new action, the brain’s onThink hook is called. The brain should respond by calling monster component’s performAction() method with a valid action name. The brain class itself contains many higher level behaviors such as fleeing and pursuit which can be used in place of performAction() to delegate decision making. If the brain can not decide what to do, Brain:wait() should be called. This will put the monster’s brain to sleep for a short time (typically 0.1s) to prevent extensive CPU usage.
* **:alert()** 	
* **:carrying(string)** 	
* **:changeAltitude()** 	
* **:charge()** 	
* **:circleStrafeHesitate()** 	
* **:circleStrafeStall()** 	
* **:dropItem(string)** 	
* **:dropItemOn(string**, string) 	
* **:flee()** 	
* **:follow()** 	
* **:getAllAroundSight()** 	Get whether the monster can see in any direction
* **:getMorale()** 	Get morale rating in range 0-100 (0 = coward, 100 = fearless)
* **:getSeeInvisible()** 	Get whether the monster can sense invisible things (such as invisible party members)
* **:getSight()** 	Get maximum sight range in squares
* **:goTo(string)** 	
* **:here(string)** 	
* **:isSafeTile(x**, y) 	
* **:meleeAttack()** 	
* **:moveBackward()** 	
* **:moveForward()** 	
* **:moveTowardsParty()** 	
* **:openLockWith(string**, string) 	
* **:operate(string)** 	
* **:performAction(**…) 	
* **:pickUpItem(string**, boolean) 	
* **:pursuit()** 	
* **:rangedAttack()** 	
* **:seek(number)** 	
* **:setAllAroundSight(boolean)** 	Set whether the monster can see in any direction
* **:setMorale(number)** 	Set morale rating in range 0-100 (0 = coward, 100 = fearless)
* **:setSeeInvisible(boolean)** 	Set whether the monster can sense invisible things (such as invisible party members)
* **:setSight(number)** 	Set maximum sight range in squares
* **:startFleeing()** 	
* **:startGuarding()** 	
* **:stepTowards(string**, number) 	
* **:stopFleeing()** 	
* **:stopGuarding()** 	
* **:strafeLeft()** 	
* **:strafeRight()** 	
* **:turnAround()** 	
* **:turnAroundAttack()** 	
* **:turnAttack()** 	
* **:turnAttackLeft()** 	
* **:turnAttackRight()** 	
* **:turnLeft()** 	
* **:turnRight()** 	
* **:turnTowardsDirection()** 	
* **:turnTowardsParty()** 	
* **:turnTowardsTarget()** 	
* **:wait()** 	
* **:wander()** 	
* **:wanderIfPartyNotDetected()** 	
BrainComponent.onThink(self) 	
BrainComponent.onBloodied(self) 	

### BurningMonsterComponent (Component)

Implements the burning condition for monsters. A monster with the burning condition is dealt ongoing fire damage until the effect’s duration ends or the monster dies.
* **:getCausedByChampion()** 	
* **:setCausedByChampion(number)** 	

### ButtonComponent (Component)

Implements wall button mechanics for an object. Requires Clickable and Animation component. When the object is clicked, the button component plays a sound, tells the animation component to play “press” animation clip and triggers its onActivate hook and connectors.
* **:getDisableSelf()** 	
* **:getSound()** 	
* **:setDisableSelf(boolean)** 	
* **:setSound(string)** 	
ButtonComponent.onActivate(self) 	

### CameraComponent (Component)

Custom camera component for rendering from arbitrary view point.
CameraComponent.onUpdate(self) 	

CameraShakeComponent (Component)

### CastSpellComponent (ItemActionComponent)

Implements cast spell actions for spell wands. When used, a spell stored in the wand is cast. Optionally the wand may have limited number of charges.
* **:deplete()** 	
* **:getCharges()** 	
* **:getEmptyGfxIndex()** 	
* **:getEmptyItem()** 	
* **:getFullGfxIndex()** 	
* **:getMaxCharges()** 	
* **:getPower()** 	
* **:getRequiredLevel()** 	
* **:getSkill()** 	
* **:getSpell()** 	
* **:recharge()** 	
* **:setCharges(number)** 	
* **:setEmptyGfxIndex(number)** 	
* **:setEmptyItem(string)** 	
* **:setFullGfxIndex(number)** 	
* **:setMaxCharges(number)** 	
* **:setPower(number)** 	
* **:setRequiredLevel(number)** 	
* **:setSkill(string)** 	
* **:setSpell(string)** 	

### Champion

Champion’s attributes, skills, traits, conditions and other statistics can be accessed through this class.
* **:addSkillPoints(amount)** 	
* **:addStatModifier(name**, amount) 	
* **:addTrait(name)** 	
* **:attack(number**, boolean) 	
* **:castSpell(number)** 	
* **:consumeFood(amount)** 	
* **:damage(dmg**, damageType) 	
* **:gainExp(xp)** 	
* **:getArmorSetPiecesEquipped(name)** 	
* **:getBaseStat(name)** 	
* **:getClass()** 	
* **:getConditionValue(name)** 	
* **:getCurrentStat(name)** 	
* **:getDualClass()** 	
* **:getEnabled()** 	
* **:getEnergy()** 	
* **:getEvasion()** 	
* **:getExp()** 	
* **:getFood()** 	
* **:getHealth()** 	
* **:getItem(slot)** 	
* **:getLevel()** 	
* **:getLoad()** 	
* **:getMaxEnergy()** 	
* **:getMaxHealth()** 	
* **:getMaxLoad()** 	
* **:getName()** 	
* **:getOrdinal()** 	
* **:getOtherHandItem(slot)** 	
* **:getProtection()** 	
* **:getRace()** 	
* **:getResistance(element)** 	
* **:getSex()** 	
* **:getSkillLevel(name)** 	
* **:getSkillPoints()** 	
* **:hasCondition(name)** 	
* **:hasTrait(name)** 	
* **:insertItem(slot**, item) 	
* **:isAlive()** 	
* **:isArmorSetEquipped(name)** 	
* **:isBodyPartWounded(slot)** 	
* **:isDualWielding()** 	
* **:isReadyToAttack(number)** 	
* **:levelUp()** 	
* **:modifyBaseStat(name**, value) 	
* **:modifyFood(amount)** 	
* **:playDamageSound()** 	
* **:playHealingIndicator()** 	
* **:playSound(name)** 	
* **:regainEnergy(amount)** 	
* **:regainHealth(amount)** 	
* **:removeCondition(name)** 	
* **:removeItem(item)** 	
* **:removeItemFromSlot(slot)** 	
* **:removeTrait(name)** 	
* **:setBaseStat(name**, value) 	
* **:setClass(class)** 	
* **:setCondition(name)** 	
* **:setConditionValue(name**, value) 	
* **:setEnabled(enabled)** 	
* **:setEnergy(energy)** 	
* **:setFood(food)** 	
* **:setHealth(health)** 	
* **:setName(name)** 	
* **:setPortrait(filename)** 	
* **:setRace(race)** 	
* **:setSex(sex)** 	
* **:setSkillPoints(points)** 	
* **:showAttackResult(any**, string) 	
* **:swapItems(slot**1, slot2) 	
* **:swapWeaponSets()** 	
* **:trainSkill(name**, times) 	
* **:upgradeBaseStat(name**, value) 	

### ChestComponent (Component)

Implements the chest opening and closing animations. A chest be optionally locked and it could be mimic.
* **:getLocked()** 	
* **:getMimic()** 	
* **:setLocked(locked)** 	
* **:setMimic(boolean)** 	

### ClickableComponent (Component)

Defines the click box of an object. onClick hook is called when the player clicks on the object. A GameObject can have any number of Clickables.
* **:getDebugDraw()** 	
* **:getFrontFacing()** 	Get whether the party needs to face the clickable to use it (default false)
* **:getMaxDistance()** 	Get maximum distance in squares (default 0)
* **:getSize()** 	
* **:setDebugDraw(boolean)** 	
* **:setFrontFacing(boolean)** 	Set whether the party needs to face the clickable to use it (default false)
* **:setMaxDistance(number)** 	Set maximum distance in squares (default 0)
* **:setSize(size)** 	
ClickableComponent.onClick(self) 	

### CloudSpellComponent (Component)

A CloudSpell deals ongoing damage to party, monsters and obtacles in the same square. The component is automatically destroyed when its duration runs out.
* **:getAttackPower()** 	
* **:getCastByChampion()** 	
* **:getDamageInterval()** 	
* **:getDamageType()** 	
* **:getDuration()** 	
* **:getSound()** 	
* **:setAttackPower(number)** 	
* **:setCastByChampion(number)** 	
* **:setDamageInterval(number)** 	
* **:setDamageType(string)** 	
* **:setDuration(time)** 	
* **:setSound(string)** 	

### Component

Base-class for all Components. A Component always belongs to one and only one GameObject. Components can be enabled and disabled. A disabled component usually acts as it would not exist in the game.
* **:addConnector(event**, target, action) 	
* **:disable()** 	
* **:enable()** 	
* **:getConnector(i)** 	
* **:getConnectorCount()** 	
* **:getOffset()** 	
* **:isEnabled()** 	
* **:removeConnector(event**, target, action) 	
* **:setOffset(offset)** 	
* **:setRotationAngles(x**, y, z) 	
Component.onInit(self) 	

### Config
Config.getKeyBinding(action) 	
Config.getRenderingQuality() 	

### Console
Console.suppressWarnings(suppress) 	
Console.warn(msg) 	

### ContainerItemComponent (Component)

Makes an item a container for other items.
* **:addItem(item)** 	
* **:getCapacity()** 	
* **:getContainerType()** 	
* **:getItem(slot)** 	
* **:getItemCount()** 	
* **:insertItem(slot**, item) 	
* **:removeItem(item)** 	
* **:removeItemFromSlot(slot)** 	
* **:setContainerType(string)** 	
ContainerItemComponent.onInsertItem(self, item, slot) 	
ContainerItemComponent.onRemoveItem(self, item, slot) 	

### ControllerComponent (Component)

Generic controller component which can be used to implement custom activate/deactivate/toggle, open/close, increment/decrement or start/stop semantics for an object. For example, if you add onActivate and onDeactivate hooks to the Controller, the controller can act as target for activate and deactivate events in the Dungeon Editor.
* **:activate()** 	
* **:close()** 	
* **:deactivate()** 	
* **:decrement()** 	
* **:getInitialState()** 	
* **:increment()** 	
* **:open()** 	
* **:pause()** 	
* **:reset()** 	
* **:setInitialState(string)** 	
* **:start()** 	
* **:stop()** 	
* **:toggle()** 	
ControllerComponent.onInitialActivate(self) 	
ControllerComponent.onInitialDeactivate(self) 	
ControllerComponent.onInitialOpen(self) 	
ControllerComponent.onInitialClose(self) 	
ControllerComponent.onActivate(self) 	
ControllerComponent.onDeactivate(self) 	
ControllerComponent.onToggle(self) 	
ControllerComponent.onOpen(self) 	
ControllerComponent.onClose(self) 	
ControllerComponent.onIncrement(self) 	
ControllerComponent.onDecrement(self) 	
ControllerComponent.onStart(self) 	
ControllerComponent.onStop(self) 	
ControllerComponent.onPause(self) 	

### CounterComponent (Component)

Counters start with an initial value and count down when activated. When counter’s value reaches zero, it calls its onActivate hook and triggers onActivate connectors.
* **:decrement()** 	
* **:getValue()** 	
* **:increment()** 	
* **:reset()** 	
* **:setInitialValue(number)** 	
* **:setValue(value)** 	
CounterComponent.onActivate(self) 	
CounterComponent.onDeactivate(self) 	

### CrabBrainComponent (BrainComponent)

Implements AI for Cave Crabs.

### CraftPotionComponent (Component)

### CrowControllerComponent (Component)

### CrowernAttackComponent (Component)

### CrystalComponent (Component)

Implements the animation and behavior of healing crystals.
* **:activate()** 	
* **:deactivate()** 	
* **:getCooldown()** 	
* **:setCooldown(number)** 	

### CrystalShardItemComponent (Component)

### DamageFlags
DamageFlags.Impact = 1 	
DamageFlags.OngoingDamage = 2 	
DamageFlags.Champion1 = 4 	
DamageFlags.Champion2 = 8 	
DamageFlags.Champion3 = 16 	
DamageFlags.Champion4 = 32 	
DamageFlags.IgnoreImmunities = 64 	
DamageFlags.HalveBackRowDamage = 128 	
DamageFlags.CameraShake = 256 	
DamageFlags.NoLingeringEffects = 512 	
DamageFlags.DamageSourceIceShards = 1024 	

### DiggingToolComponent (Component)

### DoorComponent (Component)

Door component blocks movement and projectiles from passing between two adjacent squares. Requires a Model component with a node named “gate”. The gate node is animated when the door is opened and closed. Doors can either open vertically (single doors) or horizontally (double doors).
* **:close()** 	
* **:getCloseAcceleration()** 	
* **:getCloseSound()** 	
* **:getCloseVelocity()** 	
* **:getDoorState()** 	
* **:getDoubleDoor()** 	
* **:getHitSound()** 	Get sound to play when the door is hit
* **:getKillPillars()** 	
* **:getLockSound()** 	
* **:getMaxHeight()** 	
* **:getOpenSound()** 	
* **:getOpenVelocity()** 	
* **:getOpeningDirection()** 	
* **:getPullChain()** 	
* **:getPullchainObject()** 	Get custom pullchain object
* **:getSecretDoor()** 	Get secret doors are not visible on the map
* **:getSparse()** 	
* **:isClosed()** 	
* **:isClosing()** 	
* **:isOpen()** 	
* **:isOpening()** 	
* **:isPassable()** 	
* **:open()** 	
* **:setCloseAcceleration(number)** 	
* **:setCloseSound(string)** 	
* **:setCloseVelocity(number)** 	
* **:setDoorState(state)** 	
* **:setDoubleDoor(boolean)** 	
* **:setHitSound(string)** 	Set sound to play when the door is hit
* **:setKillPillars(boolean)** 	
* **:setLockSound(string)** 	
* **:setMaxHeight(number)** 	
* **:setOpenSound(string)** 	
* **:setOpenVelocity(number)** 	
* **:setOpeningDirection(string)** 	
* **:setPullChain(enable)** 	
* **:setPullchainObject(string)** 	Set custom pullchain object
* **:setSecretDoor(boolean)** 	Set secret doors are not visible on the map
* **:setSparse(boolean)** 	
* **:toggle()** 	
DoorComponent.onOpen(self) 	
DoorComponent.onClose(self) 	
DoorComponent.onAttackedByChampion(self, champion, weapon, attack, slot) 	

### Dungeon
Dungeon.getMap(i) 	
Dungeon.getMaxLevels() 	

### DynamicObstacleComponent (Component)

### EarthquakeComponent (Component)

### Editor
Editor.isRunning() 	

### EntangledMonsterComponent (Component)

### EquipmentItemComponent (Component)

Implemented various modifiers to stats of an Champion when the item is equipped. The traits of an item define where the item can be equipped.
* **:getAccuracy()** 	Get accuracy modifier
* **:getCooldownRate()** 	Get cooldown rate modifier
* **:getCriticalChance()** 	Get critical chance modifier
* **:getDamage()** 	
* **:getDexterity()** 	Get dexterity modifier
* **:getEnergy()** 	Get energy modifier
* **:getEnergyRegenerationRate()** 	Get energy regeneration rate modifier
* **:getEvasion()** 	Get evasion modifier
* **:getExpRate()** 	Get experience rate modifier
* **:getFoodRate()** 	Get food consumption rate modifier
* **:getHealth()** 	Get health modifier
* **:getHealthRegenerationRate()** 	Get health regeneration rate modifier
* **:getProtection()** 	Get protection modifier
* **:getResistCold()** 	Get cold resistance modifier
* **:getResistFire()** 	Get fire resistance modifier
* **:getResistPoison()** 	Get poison resistance modifier
* **:getResistShock()** 	Get shock resistance modifier
* **:getSlot()** 	
* **:getStrength()** 	Get strength modifier
* **:getVitality()** 	Get vitality modifier
* **:getWillpower()** 	Get willpower modifier
* **:setAccuracy(number)** 	Set accuracy modifier
* **:setCooldownRate(number)** 	Set cooldown rate modifier
* **:setCriticalChance(number)** 	Set critical chance modifier
* **:setDamage(number)** 	
* **:setDexterity(number)** 	Set dexterity modifier
* **:setEnergy(number)** 	Set energy modifier
* **:setEnergyRegenerationRate(number)** 	Set energy regeneration rate modifier
* **:setEvasion(number)** 	Set evasion modifier
* **:setExpRate(number)** 	Set experience rate modifier
* **:setFoodRate(number)** 	Set food consumption rate modifier
* **:setHealth(number)** 	Set health modifier
* **:setHealthRegenerationRate(number)** 	Set health regeneration rate modifier
* **:setProtection(number)** 	Set protection modifier
* **:setResistCold(number)** 	Set cold resistance modifier
* **:setResistFire(number)** 	Set fire resistance modifier
* **:setResistPoison(number)** 	Set poison resistance modifier
* **:setResistShock(number)** 	Set shock resistance modifier
* **:setSlot(number)** 	
* **:setStrength(number)** 	Set strength modifier
* **:setVitality(number)** 	Set vitality modifier
* **:setWillpower(number)** 	Set willpower modifier
EquipmentItemComponent.onRecomputeStats(self, champion) 	
EquipmentItemComponent.onComputeAccuracy(self, champion, weapon, attack, attackType) 	
EquipmentItemComponent.onComputeCritChance(self, champion, weapon, attack, attackType) 	

### ExitComponent (Component)

### EyctopusBrainComponent (BrainComponent)

Implements AI for Eyctopuses.

### FireElementalBrainComponent (BrainComponent)

Implements AI for Fire Elementals.

### FirearmAttackComponent (ItemActionComponent)

Implements firearm attacks. Firearm attacks need ammo.
* **:getAccuracy()** 	Get optional accuracy bonus
* **:getAmmo()** 	Get type of ammo needed to fire the weapon (optional)
* **:getAttackPower()** 	Get attack power of the attack
* **:getAttackSound()** 	Get name of the sound effect to play (default is “swipe”)
* **:getBaseDamageStat()** 	Get base statistic used for computing damage modifier (default none)
* **:getClipSize()** 	Get (optional) clip size for revolver like weapons
* **:getDamageType()** 	Get damage type of the attack: “physical” (default), “cold”, “fire”, “poison” or “shock”
* **:getLoadedCount()** 	Get (optional) how much ammo is currently loaded in the revolver
* **:getPierce()** 	Get how many points of armor is bypassed by the attack
* **:getRange()** 	Get range in squares
* **:getRequiredLevel()** 	
* **:getSkill()** 	
* **:setAccuracy(number)** 	Set optional accuracy bonus
* **:setAmmo(string)** 	Set type of ammo needed to fire the weapon (optional)
* **:setAttackPower(number)** 	Set attack power of the attack
* **:setAttackSound(string)** 	Set name of the sound effect to play (default is “swipe”)
* **:setBaseDamageStat(number)** 	Set base statistic used for computing damage modifier (default none)
* **:setClipSize(number)** 	Set (optional) clip size for revolver like weapons
* **:setDamageType(string)** 	Set damage type of the attack: “physical” (default), “cold”, “fire”, “poison” or “shock”
* **:setLoadedCount(number)** 	Set (optional) how much ammo is currently loaded in the revolver
* **:setPierce(number)** 	Set how many points of armor is bypassed by the attack
* **:setRange(number)** 	Set range in squares
* **:setRequiredLevel(number)** 	
* **:setSkill(string)** 	
FirearmAttackComponent.onBackfire(self, champion) 	
FirearmAttackComponent.onPostAttack(self, champion, slot) 	

### FloorTriggerComponent (Component)

A floor trigger reacts to objects placed into trigger’s square. A floor trigger can be in two states: activated and deactivated. When an object is placed on a deactivated trigger, it changes to activated state and fires its onActivate hooks and connectors. Similarly when an object is removed from the square of an activated trigger, the trigger changes into deactivated state and fires its onDeactivate hooks and connectors.
* **:getActivateSound()** 	
* **:getDeactivateSound()** 	
* **:getDisableSelf()** 	
* **:getPressurePlate()** 	Get whether the floor trigger is part of an actual pressure plate device (camera is tilted down when standing on pressure plates, etc.)
* **:getTriggeredByDigging()** 	
* **:getTriggeredByEntityType()** 	
* **:getTriggeredByItem()** 	
* **:getTriggeredByMonster()** 	
* **:getTriggeredByParty()** 	
* **:getTriggeredByPushableBlock()** 	
* **:isActivated()** 	
* **:isDeactivated()** 	
* **:setActivateSound(string)** 	
* **:setDeactivateSound(string)** 	
* **:setDisableSelf(boolean)** 	
* **:setPressurePlate(boolean)** 	Set whether the floor trigger is part of an actual pressure plate device (camera is tilted down when standing on pressure plates, etc.)
* **:setTriggeredByDigging(boolean)** 	
* **:setTriggeredByEntityType(string)** 	
* **:setTriggeredByItem(boolean)** 	
* **:setTriggeredByMonster(boolean)** 	
* **:setTriggeredByParty(boolean)** 	
* **:setTriggeredByPushableBlock(boolean)** 	
FloorTriggerComponent.onActivate(self) 	
FloorTriggerComponent.onDeactivate(self) 	
FloorTriggerComponent.onToggle(self) 	

### FogParamsComponent (Component)

Overrides fog parameters for indoor scenes. This component is used to make the fog green in Herder’s Den level in the main campaign. Only works indoors! The Sky component defines fog parameters for outdoor scenes.
* **:getFogColor()** 	
* **:getFogMode()** 	
* **:getFogRange()** 	
* **:setFogColor(vec)** 	
* **:setFogMode(string)** 	
* **:setFogRange(table)** 	

### FogParticlesComponent (Component)

Adds particle fog effect to the scene. The effect quite heavy on performance so use it wisely.
* **:getColor**1() 	
* **:getColor**2() 	
* **:getColor**3() 	
* **:getOpacity()** 	
* **:getParticleSize()** 	
* **:getTexture()** 	
* **:setColor**1(vec) 	
* **:setColor**2(vec) 	
* **:setColor**3(vec) 	
* **:setOpacity(number)** 	
* **:setParticleSize(number)** 	
* **:setTexture(texture)** 	

### ForceFieldComponent (Component)

### FrozenMonsterComponent (Component)

### GameMode
GameMode.advanceTime(amount) 	
GameMode.completeGame(filename) 	
GameMode.fadeIn(color, length) 	
GameMode.fadeOut(color, length) 	
GameMode.getTimeOfDay() 	
GameMode.playStream(name) 	
GameMode.playVideo(filename) 	
GameMode.setCamera(camera) 	
GameMode.setMaxStatistic(stat, max) 	
GameMode.setStatistic(stat) 	
GameMode.setTimeOfDay(time) 	
GameMode.showImage(filename) 	

### GameObject

GameObject is a container for Components. A GameObject has a position and orientation in the world.
* **:createComponent(string)** 	
* **:destroy()** 	
* **:destroyDelayed()** 	
* **:getComponent(name)** 	
* **:getElevation()** 	
* **:getFullId()** 	
* **:getPosition()** 	
* **:getSubtileOffset()** 	
* **:getWorldForward()** 	
* **:getWorldPosition()** 	
* **:getWorldPositionY()** 	
* **:getWorldRotation()** 	
* **:playSound(name)** 	
* **:removeAllComponents()** 	
* **:removeComponent(component)** 	
* **:setPosition(x**, y, facing, elevation, level) 	
* **:setSubtileOffset(x**, y) 	
* **:setWorldPosition()** 	
* **:setWorldPositionY(y)** 	
* **:setWorldRotation(**…) 	
* **:setWorldRotationAngles(x**, y, z) 	
* **:setWorldRotationAnglesWithOrder(x**, y, z, order) 	
* **:spawn(name)** 	

### GoromorgBrainComponent (BrainComponent)

Implements AI for Goromorgs.

### GoromorgShieldComponent (Component)

Implements the Goromorg shield effect for monsters. The shielded monster is invulnerable to all damage. Instead the damage is directed to the shield. When the shield’s energy is depleted the shield is destroyed.
* **:getEnergy()** 	
* **:setEnergy(number)** 	

### GraphicsContext
GraphicsContext.button(id, x, y, width, height) 	
GraphicsContext.color(r, g, b, a) 	
GraphicsContext.drawImage(image, x, y) 	
GraphicsContext.drawImage2(image, x, y, srcX, srcY, srcWidth, srcHeight, destWidth, destHeight) 	
GraphicsContext.drawParagraph(text, x, y, width) 	
GraphicsContext.drawRect(x, y, width, height) 	
GraphicsContext.drawText(text, x, y) 	
GraphicsContext.font(font) 	
GraphicsContext.keyDown(key) 	
GraphicsContext.mouseDown(button) 	
GraphicsContext.width 	
GraphicsContext.height 	
GraphicsContext.mouseX 	
GraphicsContext.mouseY 	

### GravityComponent (Component)

Makes the object fall unless it is on ground or supported by a surface or a platform.
* **:getDestroySelf()** 	Get whether component should be destroyed when it impacts ground
* **:getFallingSpeed()** 	
* **:isFalling()** 	
* **:setDestroySelf(boolean)** 	Set whether component should be destroyed when it impacts ground
* **:setFallingSpeed(speed)** 	

### HealthComponent (Component)

Makes the object breakable. Typically used with Obstacle component to make breakable obstacles. When the health value reaches zero, the object is destroyed.
* **:getDieSound()** 	
* **:getHealth()** 	
* **:getImmunities()** 	
* **:getInvulnerable()** 	Get whether the object is invulnerable to all damage
* **:getSpawnOnDeath()** 	
* **:setDieSound(string)** 	
* **:setHealth(number)** 	
* **:setImmunities(table)** 	
* **:setInvulnerable(boolean)** 	Set whether the object is invulnerable to all damage
* **:setSpawnOnDeath(string)** 	
HealthComponent.onDie(self) 	

### HeightmapComponent (Component)

### HerderBigBrainComponent (BrainComponent)

Implements AI for Big Herders.

### HerderSmallBrainComponent (BrainComponent)

Implements AI for Small Herders.

### IceGuardianBrainComponent (BrainComponent)

Implements AI for Ice Guardians.

### IceLizardBrainComponent (BrainComponent)

Implements AI for Ice Lizards.

### IceShardsComponent (Component)

Implements the Ice Shards spell.
* **:getDelay()** 	
* **:getRange()** 	
* **:grantTemporaryImmunity(GameObject**, number) 	
* **:setDelay(number)** 	
* **:setRange(number)** 	

### ItemActionComponent (Component)

Base-class for item actions (usually attacks). onAttack hook is called when the item’s action is performed by an champion.
* **:getBuildup()** 	Get power attack buildup time (default 1 second)
* **:getChainAction()** 	
* **:getChainActionDelay()** 	
* **:getCooldown()** 	
* **:getEnergyCost()** 	
* **:getGameEffect()** 	
* **:getNextChainAction()** 	
* **:getRepeatCount()** 	
* **:getRepeatDelay()** 	
* **:getRequirements()** 	Get list of skill requirements, e.g. { “two_handed”, 1, “axes”, 3 }
* **:getRequirementsText()** 	
* **:getUiName()** 	Get power attack name
* **:setBuildup(number)** 	Set power attack buildup time (default 1 second)
* **:setChainAction(string)** 	
* **:setChainActionDelay(number)** 	
* **:setCooldown(number)** 	
* **:setEnergyCost(number)** 	
* **:setGameEffect(string)** 	
* **:setRepeatCount(number)** 	
* **:setRepeatDelay(number)** 	
* **:setRequirements(table)** 	Set list of skill requirements, e.g. { “two_handed”, 1, “axes”, 3 }
* **:setUiName(string)** 	Set power attack name
ItemActionComponent.onAttack(self, champion, slot, chainIndex) 	

### ItemComponent (Component)

Makes the object an item that can be picked up, dropped, thrown and placed into champions’ hands and inventory. Requires Model component.
* **:addTrait(trait)** 	
* **:getAchievement()** 	Get achievement unlocked when the item is first picked up
* **:getArmorSet()** 	Get the name of the armor set the item belongs to
* **:getCharges()** 	
* **:getConvertToItemOnImpact()** 	
* **:getDescription()** 	Get textual description of the item
* **:getFitContainer()** 	Get whether the item fits inside containers such as sacks or wooden boxes (default true)
* **:getFormattedName()** 	
* **:getFragile()** 	
* **:getFuel()** 	
* **:getGameEffect()** 	
* **:getGfxAtlas()** 	Get filename of the icon texture
* **:getGfxIndex()** 	Get index of icon in texture atlas
* **:getGfxIndexInHand()** 	Get index of in-hand icon
* **:getGfxIndexPowerAttack()** 	Get index of charging power attack icon
* **:getImpactSound()** 	Get sound which is played when projectile item hits wall or a wall is hit with melee attack
* **:getJammed()** 	
* **:getMultiple()** 	Get minimum count of items for splitting stacks
* **:getPrimaryAction()** 	Get name of the component to trigger when item is clicked in the attack panel
* **:getProjectileRotationSpeed()** 	
* **:getProjectileRotationX()** 	
* **:getProjectileRotationY()** 	
* **:getProjectileRotationZ()** 	
* **:getSecondaryAction()** 	Get name of the component to trigger when it’s secondary action is used
* **:getSharpProjectile()** 	Get whether the item sticks to monsters on impact when thrown
* **:getStackSize()** 	
* **:getStackable()** 	Get whether the item is stackable
* **:getTotalWeight()** 	
* **:getUiName()** 	Get the name shown to the player
* **:getWeight()** 	Get weight of the item in kilograms
* **:hasTrait(trait)** 	
* **:removeTrait(trait)** 	
* **:setAchievement(string)** 	Set achievement unlocked when the item is first picked up
* **:setArmorSet(string)** 	Set the name of the armor set the item belongs to
* **:setCharges(number)** 	
* **:setConvertToItemOnImpact(string)** 	
* **:setDescription(string)** 	Set textual description of the item
* **:setFitContainer(boolean)** 	Set whether the item fits inside containers such as sacks or wooden boxes (default true)
* **:setFragile(boolean)** 	
* **:setFuel(number)** 	
* **:setGameEffect(string)** 	
* **:setGfxAtlas(string)** 	Set filename of the icon texture
* **:setGfxIndex(number)** 	Set index of icon in texture atlas
* **:setGfxIndexInHand(number)** 	Set index of in-hand icon
* **:setGfxIndexPowerAttack(number)** 	Set index of charging power attack icon
* **:setImpactSound(string)** 	Set sound which is played when projectile item hits wall or a wall is hit with melee attack
* **:setJammed(boolean)** 	
* **:setMultiple(number)** 	Set minimum count of items for splitting stacks
* **:setPrimaryAction(string)** 	Set name of the component to trigger when item is clicked in the attack panel
* **:setProjectileRotationSpeed(number)** 	
* **:setProjectileRotationX(number)** 	
* **:setProjectileRotationY(number)** 	
* **:setProjectileRotationZ(number)** 	
* **:setSecondaryAction(string)** 	Set name of the component to trigger when it’s secondary action is used
* **:setSharpProjectile(boolean)** 	Set whether the item sticks to monsters on impact when thrown
* **:setStackSize(count)** 	
* **:setStackable(boolean)** 	Set whether the item is stackable
* **:setTraits(traits)** 	
* **:setUiName(string)** 	Set the name shown to the player
* **:setWeight(number)** 	Set weight of the item in kilograms
* **:updateBoundingBox()** 	
ItemComponent.onThrowAttackHitMonster(self, monster) 	
ItemComponent.onEquipItem(self, champion, slot) 	
ItemComponent.onUnequipItem(self, champion, slot) 	

### ItemConstrainBoxComponent (Component)

### ItemSlot
ItemSlot.Weapon = 1 	
ItemSlot.OffHand = 2 	
ItemSlot.Head = 3 	
ItemSlot.Chest = 4 	
ItemSlot.Legs = 5 	
ItemSlot.Feet = 6 	
ItemSlot.Cloak = 7 	
ItemSlot.Necklace = 8 	
ItemSlot.Gloves = 9 	
ItemSlot.Bracers = 10 	
ItemSlot.Weapon2 = 11 	
ItemSlot.OffHand2 = 12 	
ItemSlot.BackpackFirst = 13 	
ItemSlot.BackpackLast = 32 	
ItemSlot.MaxSlots = 32 	

### LadderComponent (Component)

### LensFlareComponent (Component)

### LeverComponent (Component)

A controller component that implements lever mechanics for an object. The GameObject should have a Clickable and an Animation component with “activate” and “deactivate” animation clips attached to it.
* **:getDisableSelf()** 	
* **:getSound()** 	
* **:isActivated()** 	
* **:isDeactivated()** 	
* **:setDisableSelf(boolean)** 	
* **:setSound(string)** 	
* **:setState(state)** 	
* **:toggle()** 	
LeverComponent.onActivate(self) 	
LeverComponent.onDeactivate(self) 	
LeverComponent.onToggle(self) 	

### LightComponent (Component)

Dynamic light source for rendering. A single GameObject can have multiple Light components.
* **:fadeIn(time)** 	
* **:fadeOut(time)** 	
* **:getBrightness()** 	
* **:getCastShadow()** 	
* **:getClipDistance()** 	
* **:getColor()** 	
* **:getColor**2() 	
* **:getColor**3() 	
* **:getDebugDraw()** 	
* **:getDestroyObject()** 	
* **:getDirection()** 	
* **:getDisableSelf()** 	
* **:getFadeOut()** 	
* **:getRange()** 	
* **:getShadowMapSize()** 	
* **:getSpotAngle()** 	
* **:getSpotSharpness()** 	
* **:getStaticShadowDistance()** 	
* **:getStaticShadows()** 	
* **:getType()** 	
* **:setBrightness(brightness)** 	
* **:setCastShadow(castShadow)** 	
* **:setClipDistance(face**, distance) 	
* **:setColor(color)** 	
* **:setColor**2(color) 	
* **:setColor**3(color) 	
* **:setDebugDraw(debugDraw)** 	
* **:setDestroyObject(boolean)** 	
* **:setDirection(direction)** 	
* **:setDisableSelf(boolean)** 	
* **:setFadeOut(time)** 	
* **:setRange(range)** 	
* **:setShadowMapSize(size)** 	
* **:setSpotAngle(angle)** 	
* **:setSpotSharpness(sharpness)** 	
* **:setStaticShadowDistance(number)** 	
* **:setStaticShadows(boolean)** 	
* **:setType(type)** 	
LightComponent.onUpdate(self) 	

### LindwormBrainComponent (BrainComponent)

Implements AI for the Lindworm.

### LindwormChargeComponent (Component)

### LindwormFlyComponent (Component)

### LockComponent (Component)

A controller component that implements lock mechanics for an object. Requires Clickable component.
* **:getOpenedBy()** 	
* **:getSound()** 	
* **:setOpenedBy(string)** 	
* **:setSound(string)** 	
LockComponent.onActivate(self) 	

### MagmaGolemBrainComponent (BrainComponent)

Implements AI for Magma Golems.

### Map

Contains all entities (also known as GameObjects) of a dungeon level. Map size is currently always 32 by 32.
* **:allEntities()** 	
* **:checkLineOfFire(number**, number, number, number, number) 	
* **:checkLineOfSight(number**, number, number, number, number) 	
* **:checkObstacle(GameObject**, number) 	
* **:checkObstacle**2(GameObject, number, number, number, number) 	
* **:entitiesAt(number**, number) 	
* **:getAdjacentLevel(number**, number, number) 	
* **:getAutomapTile(number**, number) 	
* **:getCeilingElevation(number**, number) 	
* **:getElevation(number**, number) 	
* **:getHeight()** 	
* **:getLevelCoord()** 	
* **:getModuleHeight()** 	
* **:getName()** 	
* **:getWidth()** 	
* **:isBlocked(x**, y, elevation) 	
* **:isObstacle(x**, y, elevation) 	
* **:isVisited()** 	
* **:isWall(x**, y) 	
* **:mapToWorld(x**, y) 	
* **:setAutomapTile(number**, number, number) 	
* **:worldToMap(pos)** 	

### MapGraphicsComponent (Component)

Adds custom graphics to the automap.
* **:getImage()** 	
* **:getOffset**0() 	
* **:getOffset**1() 	
* **:getOffset**2() 	
* **:getOffset**3() 	
* **:getRotate()** 	
* **:setImage(image)** 	
* **:setOffset**0(vec) 	
* **:setOffset**1(vec) 	
* **:setOffset**2(vec) 	
* **:setOffset**3(vec) 	
* **:setRotate(boolean)** 	

### MapMarkerComponent (Component)

Adds a marker with text on the automap.
* **:getText()** 	
* **:setText(string)** 	

### MaterialEx

Holds parameters of a rendering material. Materials can only be accessed from material definition’s onUpdate hooks.
* **:setParam(string**, number) 	
* **:setTexcoordScaleOffset(number**, number, number, number) 	
* **:setTexture(string**, string) 	

### MeleeAttackComponent (ItemActionComponent)

Implements melee attack action for items. Melee attacks can hit and damage a single target in front of the party.
* **:getAccuracy()** 	Get optional accuracy bonus
* **:getAttackPower()** 	Get attack power of the attack
* **:getAttackSound()** 	Get name of the sound effect to play (default “swipe”)
* **:getBaseDamageStat()** 	Get base statistic used for computing damage modifier (default “strength”)
* **:getCameraShake()** 	
* **:getCauseCondition()** 	
* **:getConditionChance()** 	
* **:getDamageType()** 	Get damage type of the attack: “physical” (default), “cold”, “fire”, “poison” or “shock”
* **:getPierce()** 	Get how many points of armor is bypassed by the attack
* **:getReachWeapon()** 	Get a boolean flag, if enabled the weapon can be used to attack from the backrow
* **:getRequiredLevel()** 	
* **:getSkill()** 	
* **:getSwipe()** 	Get name of the swipe animation to play (default “horizontal”)
* **:getUnarmedAttack()** 	
* **:setAccuracy(number)** 	Set optional accuracy bonus
* **:setAttackPower(number)** 	Set attack power of the attack
* **:setAttackSound(string)** 	Set name of the sound effect to play (default “swipe”)
* **:setBaseDamageStat(string)** 	Set base statistic used for computing damage modifier (default “strength”)
* **:setCameraShake(boolean)** 	
* **:setCauseCondition(string)** 	
* **:setConditionChance(number)** 	
* **:setDamageType(string)** 	Set damage type of the attack: “physical” (default), “cold”, “fire”, “poison” or “shock”
* **:setPierce(number)** 	Set how many points of armor is bypassed by the attack
* **:setReachWeapon(boolean)** 	Set a boolean flag, if enabled the weapon can be used to attack from the backrow
* **:setRequiredLevel(number)** 	
* **:setSkill(string)** 	
* **:setSwipe(string)** 	Set name of the swipe animation to play (default “horizontal”)
* **:setUnarmedAttack(boolean)** 	
MeleeAttackComponent.onPostAttack(self, champion, slot) 	
MeleeAttackComponent.onHitMonster(self, monster, tside, damage, champion) 	

### MeleeBrainComponent (BrainComponent)

Implements AI for generic (stupid) melee monsters.

### MersenneTwister
MersenneTwister.create(seed) 	
MersenneTwister.random() 	
MersenneTwister.randomInt(min, max) 	

### MimicCameraAnimationComponent (Component)

### ModelComponent (Component)

3D model for rendering. A single GameObject can have multiple Model components.
* **:getBoundBox()** 	
* **:getCastShadow()** 	
* **:getDebugDraw()** 	
* **:getDissolveEnd()** 	
* **:getDissolveStart()** 	
* **:getEmissiveColor()** 	
* **:getMaterial()** 	
* **:getMaterialOverrides()** 	
* **:getModel()** 	
* **:getReflection()** 	
* **:getRenderHack()** 	
* **:getShadowLod()** 	
* **:getSortOffset()** 	
* **:getStaticShadow()** 	
* **:getStoreSourceData()** 	
* **:setBoundBox(desc)** 	
* **:setCastShadow(enable)** 	
* **:setDebugDraw(debugDraw)** 	
* **:setDissolveEnd(number)** 	
* **:setDissolveStart(number)** 	
* **:setEmissiveColor(color)** 	
* **:setMaterial(material)** 	
* **:setMaterialOverrides(map)** 	
* **:setModel(filename)** 	
* **:setReflection(boolean)** 	
* **:setRenderHack(hack)** 	
* **:setShadowLod(number)** 	
* **:setSortOffset(offset)** 	
* **:setStaticShadow(enable)** 	
* **:setStoreSourceData(boolean)** 	
* **:updateLods()** 	

### MonsterActionComponent (Component)

Implements a custom monster action. An action is always connected with an animation that controls when the action starts and ends. onBeginAction and onEndAction hooks are called when the action is started and ended. onAnimationEvent hook is called when an animation event is triggered.
* **:getAnimation()** 	
* **:getCooldown()** 	
* **:setAnimation(string)** 	
* **:setCooldown(number)** 	
MonsterActionComponent.onBeginAction(self) 	
MonsterActionComponent.onEndAction(self) 	
MonsterActionComponent.onAnimationEvent(self, event) 	

### MonsterAttackComponent (MonsterActionComponent)

Implements a monster attack action. A monster can have more than one attacks.
* **:getAccuracy()** 	
* **:getAnimationSpeed()** 	
* **:getAnimations()** 	
* **:getAttackFromBehindAnimation()** 	
* **:getAttackPower()** 	
* **:getAttackType()** 	
* **:getCameraShake()** 	
* **:getCameraShakeDuration()** 	
* **:getCameraShakeIntensity()** 	
* **:getCauseCondition()** 	
* **:getChangeFacing()** 	
* **:getConditionChance()** 	
* **:getDirection()** 	
* **:getImpactSound()** 	
* **:getKnockback()** 	
* **:getMaxDistance()** 	
* **:getMinDistance()** 	
* **:getProjectileHeight()** 	
* **:getProjectileOriginNode()** 	
* **:getReach()** 	
* **:getRepeatChance()** 	
* **:getScreenEffect()** 	
* **:getShootProjectile()** 	
* **:getSound()** 	
* **:getTurnToAttackDirection()** 	
* **:resetCooldown()** 	
* **:setAccuracy(number)** 	
* **:setAnimationSpeed(number)** 	
* **:setAnimations(anims)** 	
* **:setAttackFromBehindAnimation(string)** 	
* **:setAttackPower(number)** 	
* **:setAttackType(string)** 	
* **:setCameraShake(boolean)** 	
* **:setCameraShakeDuration(number)** 	
* **:setCameraShakeIntensity(number)** 	
* **:setCauseCondition(table)** 	
* **:setChangeFacing(number)** 	
* **:setConditionChance(number)** 	
* **:setDirection(number)** 	
* **:setImpactSound(string)** 	
* **:setKnockback(boolean)** 	
* **:setMaxDistance(number)** 	
* **:setMinDistance(number)** 	
* **:setProjectileHeight(number)** 	
* **:setProjectileOriginNode(string)** 	
* **:setReach(number)** 	
* **:setRepeatChance(number)** 	
* **:setScreenEffect(string)** 	
* **:setShootProjectile(string)** 	
* **:setSound(string)** 	
* **:setTurnToAttackDirection(boolean)** 	
* **:startCooldown()** 	
MonsterAttackComponent.onAttack(self) 	
MonsterAttackComponent.onAttackHit(self, champion) 	
MonsterAttackComponent.onDealDamage(self, champion, damage) 	

### MonsterChangeAltitudeComponent (Component)

### MonsterChargeComponent (Component)

Implements a monster charge action. When the action is started, it first plays the “chargeBegin” animation after which it alternates between “chargeContinue1″ and “chargeContinue2″ animations until the charge ends. Each animation moves the monster forward by one square.
* **:getAttackPower()** 	
* **:getCooldown()** 	
* **:getSound()** 	
* **:setAttackPower(number)** 	
* **:setCooldown(number)** 	
* **:setSound(string)** 	

### MonsterComponent (Component)

Makes the object a monster. Requires Model, Animation and a brain component. Most monsters (depending on the brain) also require MonsterMove, MonsterTurn and MonsterAttack components.
* **:addItem(item)** 	
* **:addTrait(trait)** 	
* **:attack()** 	
* **:die()** 	
* **:dropAllItems()** 	
* **:getCapsuleHeight()** 	
* **:getCapsuleRadius()** 	
* **:getCollisionRadius()** 	
* **:getCurrentAction()** 	
* **:getDeathEffect()** 	
* **:getDieSound()** 	
* **:getEvasion()** 	
* **:getExp()** 	
* **:getFlying()** 	
* **:getFootstepSound()** 	
* **:getGroupSize()** 	
* **:getHeadRotation()** 	Get head node rotation for stun effect
* **:getHealth()** 	
* **:getHitEffect()** 	
* **:getHitSound()** 	
* **:getIdleAnimation()** 	
* **:getImmunities()** 	
* **:getLevel()** 	
* **:getLootDrop()** 	
* **:getMaxHealth()** 	
* **:getMeshName()** 	
* **:getMonsterFlag(string)** 	
* **:getProtection()** 	
* **:getResistance()** 	
* **:getShape()** 	
* **:getSwarm()** 	
* **:hasTrait(trait)** 	
* **:isAlive()** 	
* **:isChangingAltitude()** 	
* **:isFalling()** 	
* **:isGroupLeader()** 	
* **:isIdle()** 	
* **:isImmuneTo(effect)** 	
* **:isInBackRow()** 	
* **:isInvulnerable()** 	
* **:isMoving()** 	
* **:isPerformingAction(name)** 	
* **:isReadyToAct()** 	
* **:knockback(direction)** 	
* **:moveBackward()** 	
* **:moveForward()** 	
* **:performAction(name)** 	
* **:removeItem(item)** 	
* **:removeTrait(trait)** 	
* **:setAIState(state)** 	
* **:setCapsuleHeight(number)** 	
* **:setCapsuleRadius(number)** 	
* **:setCollisionRadius(number)** 	
* **:setCondition(condition)** 	
* **:setDeathEffect(string)** 	
* **:setDieSound()** 	
* **:setEvasion(number)** 	
* **:setExp(number)** 	
* **:setFlying(boolean)** 	
* **:setFootstepSound(string)** 	
* **:setHeadRotation(vec)** 	Set head node rotation for stun effect
* **:setHealth(health)** 	
* **:setHitEffect(string)** 	
* **:setHitSound(string)** 	
* **:setIdleAnimation(string)** 	
* **:setImmunities(immunities)** 	
* **:setLevel(level)** 	
* **:setLootDrop(table)** 	
* **:setMaxHealth(health)** 	
* **:setMeshName(string)** 	
* **:setMonsterFlag(string**, boolean) 	
* **:setProtection(number)** 	
* **:setResistances(resists)** 	
* **:setShape(shape)** 	
* **:setSwarm(boolean)** 	
* **:setTraits(traits)** 	
* **:shootProjectile(projectile**, height, attackPower) 	
* **:showDamageText(text)** 	
* **:strafeLeft()** 	
* **:strafeRight()** 	
* **:throwItem(item**, height, attackPower) 	
* **:turnLeft()** 	
* **:turnRight()** 	
MonsterComponent.onProjectileHit(self, item, damage, damageType) 	
MonsterComponent.onPerformAction(self, name) 	
MonsterComponent.onDamage(self, damage, damageType) 	
MonsterComponent.onDie(self) 	

### MonsterDropItemComponent (Component)

### MonsterGroupComponent (Component)

Spawns a group of monsters when the next time the level is updated.
* **:getAIState()** 	
* **:getCount()** 	
* **:getLevel()** 	
* **:getMonsterType()** 	
* **:setAIState(state)** 	
* **:setCount(number)** 	
* **:setLevel(number)** 	
* **:setMonsterType(string)** 	
* **:spawnNow()** 	

### MonsterJumpComponent (Component)

### MonsterKnockbackComponent (Component)

### MonsterLightCullerComponent (Component)

### MonsterMoveAttackComponent (Component)

### MonsterMoveComponent (Component)

Implements low level movement behavior for monsters.
* **:getAnimationSpeed()** 	
* **:getAnimations()** 	
* **:getCooldown()** 	
* **:getDashChance()** 	
* **:getMoveBackwardAnimation()** 	
* **:getMoveForwardAnimation()** 	
* **:getResetBasicAttack()** 	
* **:getSound()** 	
* **:getStrafeLeft()** 	
* **:getStrafeLeftAnimation()** 	
* **:getStrafeRight()** 	
* **:getStrafeRightAnimation()** 	
* **:getTurnDir()** 	
* **:setAnimationSpeed(number)** 	
* **:setAnimations(anims)** 	
* **:setCooldown(number)** 	
* **:setDashChance(number)** 	
* **:setMoveBackwardAnimation(string)** 	
* **:setMoveForwardAnimation(string)** 	
* **:setResetBasicAttack(boolean)** 	
* **:setSound(string)** 	
* **:setStrafeLeft(boolean)** 	
* **:setStrafeLeftAnimation(string)** 	
* **:setStrafeRight(boolean)** 	
* **:setStrafeRightAnimation(string)** 	
* **:setTurnDir(number)** 	
MonsterMoveComponent.onUnlinkMonsterGroup(self) 	

### MonsterOperateDeviceComponent (Component)

### MonsterPickUpItemComponent (Component)

### MonsterStealWeaponComponent (Component)

### MonsterTurnComponent (Component)

Implements low level turning behavior for monsters.
* **:getAnimationSpeed()** 	
* **:getAnimations()** 	
* **:getCooldown()** 	
* **:getResetBasicAttack()** 	
* **:getSound()** 	
* **:getTurnAroundAnimation()** 	
* **:getTurnLeftAnimation()** 	
* **:getTurnRightAnimation()** 	
* **:setAnimationSpeed(number)** 	
* **:setAnimations(anims)** 	
* **:setCooldown(number)** 	
* **:setResetBasicAttack(boolean)** 	
* **:setSound(string)** 	
* **:setTurnAroundAnimation(anim)** 	
* **:setTurnLeftAnimation(anim)** 	
* **:setTurnRightAnimation(anim)** 	

### MonsterWarpComponent (Component)

### MosquitoSwarmBrainComponent (BrainComponent)

Implements AI for Mosquito Swarms.

### NullComponent (Component)

### ObstacleComponent (Component)

Blocks movement for party and monsters. Optionally prevents placing items into obstacle’s square. Use the Health component to make the obstacle breakable.
* **:getBlockItems()** 	Get whether items can be dropped to obstacle’s square
* **:getBlockMonsters()** 	Get whether the obstacle blocks monster movement
* **:getBlockParty()** 	Get whether the obstacle blocks party movement
* **:getHitEffect()** 	Get particle effect to play when obstacle is hit
* **:getHitSound()** 	Get sound to play when obstacle is hit
* **:getRepelProjectiles()** 	Get whether impacted projectiles should be pushed out of obstacle’s square
* **:setBlockItems(boolean)** 	Set whether items can be dropped to obstacle’s square
* **:setBlockMonsters(boolean)** 	Set whether the obstacle blocks monster movement
* **:setBlockParty(boolean)** 	Set whether the obstacle blocks party movement
* **:setHitEffect(string)** 	Set particle effect to play when obstacle is hit
* **:setHitSound(string)** 	Set sound to play when obstacle is hit
* **:setRepelProjectiles(boolean)** 	Set whether impacted projectiles should be pushed out of obstacle’s square

### OccluderComponent (Component)

### OgreBrainComponent (BrainComponent)

Implements AI for Ogres.

### ParticleComponent (Component)

Adds a particle effect to the GameObject. A single GameObject can have multiple Particle components.
* **:fadeIn(time)** 	
* **:fadeOut(time)** 	
* **:getDebugDraw()** 	
* **:getDestroyObject()** 	Get whether game object should be automatically destroyed when particle system is finished
* **:getDestroySelf()** 	Get whether particle component should be automatically destroyed when particle system is finished
* **:getDisableSelf()** 	Get whether particle component should be automatically disabled when particle system is finished
* **:getEmitterMesh()** 	
* **:getParticleSystem()** 	
* **:getSortOffset()** 	
* **:restart()** 	
* **:setDebugDraw(boolean)** 	
* **:setDestroyObject(boolean)** 	Set whether game object should be automatically destroyed when particle system is finished
* **:setDestroySelf(boolean)** 	Set whether particle component should be automatically destroyed when particle system is finished
* **:setDisableSelf(boolean)** 	Set whether particle component should be automatically disabled when particle system is finished
* **:setEmitterMesh(modelFile)** 	
* **:setFadeOut(number)** 	
* **:setParticleSystem(name)** 	
* **:setSortOffset(offset)** 	
* **:start()** 	
* **:stop()** 	

### PartyComponent (Component)

The singular party component that holds the four champions. Champion’s position in the party can change when party formation is changed. However champions can be identified with their ordinal number that never changes.
* **:getChampion(index)** 	
* **:getChampionByOrdinal(ordinal)** 	
* **:grapple(time)** 	
* **:heal()** 	
* **:isCarrying(string)** 	
* **:isClimbing()** 	
* **:isFalling()** 	
* **:isMoving()** 	
* **:isResting()** 	
* **:knockback(direction)** 	
* **:playScreenEffect(filename)** 	
* **:rest()** 	
* **:shakeCamera(**…, number) 	
* **:swapChampions(i**, j) 	
* **:wakeUp(restInterrupted)** 	
PartyComponent.onCastSpell(self, champion, spell) 	
PartyComponent.onDamage(self, champion, damage, damageType) 	
PartyComponent.onDie(self, champion) 	
PartyComponent.onAttack(self, champion, action, slot) 	
PartyComponent.onLevelUp(self, champion) 	
PartyComponent.onReceiveCondition(self, champion, condition) 	
PartyComponent.onDrawGui(self, context) 	
PartyComponent.onDrawInventory(self, context, champion) 	
PartyComponent.onDrawStats(self, context, champion) 	
PartyComponent.onDrawSkills(self, context, champion) 	
PartyComponent.onDrawTraits(self, context, champion) 	
PartyComponent.onPickUpItem(self, item) 	
PartyComponent.onProjectileHit(self, champion, item, damage, damageType) 	
PartyComponent.onRest(self) 	
PartyComponent.onWakeUp(self) 	
PartyComponent.onTurn(self, direction) 	
PartyComponent.onMove(self, direction) 	

### PitComponent (Component)

Implements pit mechanics for an object. Non-flying monsters, items and party fall down to level below if the pit is open.
* **:close()** 	
* **:getState()** 	
* **:isClosed()** 	
* **:isOpen()** 	
* **:open()** 	
* **:setState(state)** 	
* **:toggle()** 	

### PlatformComponent (Component)

### PoisonCloudAttackComponent (Component)

### PoisonedMonsterComponent (Component)

Implements the poisoned condition for monsters. A monster with the poisoned condition is dealt ongoing poisoned damage until the effect’s duration ends or the monster dies.
* **:getCausedByChampion()** 	
* **:setCausedByChampion(number)** 	

### PortalComponent (Component)
PortalComponent.onArrival(self) 	

### ProjectileColliderComponent (Component)

Defines the collision box for projectile-object collisions. Walls, doors, monsters and the party are implicitly projectile colliders and do not need ProjectileCollider components.
* **:getCollisionGroup()** 	Get collision group for filtering unwanted collisions (default 1)
* **:getDebugDraw()** 	
* **:getSize()** 	
* **:setCollisionGroup(number)** 	Set collision group for filtering unwanted collisions (default 1)
* **:setDebugDraw(boolean)** 	
* **:setSize(size)** 	

### ProjectileComponent (Component)

Causes the object to fly towards its facing direction. When the projectile hits something its onProjectileHit hook is called.
* **:getAngularVelocity()** 	
* **:getAttackPower()** 	Get piggy back data for projectile attacks and spells
* **:getCastByChampion()** 	
* **:getCollisionMask()** 	Get collision mask for filtering unwanted collisions (default 1)
* **:getDestroyOnImpact()** 	Get destroy game object on impact
* **:getFallingVelocity()** 	
* **:getGravity()** 	
* **:getHitEffect()** 	
* **:getRadius()** 	
* **:getSpawnOffsetY()** 	
* **:getVelocity()** 	
* **:pushForward()** 	
* **:setAngularVelocity(number)** 	
* **:setAttackPower(number)** 	Set piggy back data for projectile attacks and spells
* **:setCastByChampion(boolean)** 	
* **:setCollisionMask(number)** 	Set collision mask for filtering unwanted collisions (default 1)
* **:setDestroyOnImpact(boolean)** 	Set destroy game object on impact
* **:setFallingVelocity(number)** 	
* **:setGravity(number)** 	
* **:setHitEffect(string)** 	
* **:setIgnoreEntity(ent)** 	
* **:setRadius(number)** 	
* **:setSpawnOffsetY(number)** 	
* **:setVelocity(number)** 	
ProjectileComponent.onProjectileHit(self, what, entity) 	

### ProjectileImpactComponent (Component)

Implements custom hit reaction for a projectile hit. This component is obsolete and not used by the main campaign. Use an onProjectileHit hook in the Projectile component instead.
ProjectileImpactComponent.onHitEntity(self, entity) 	
ProjectileImpactComponent.onHitMonster(self, monster) 	
ProjectileImpactComponent.onHitParty(self, party) 	

### PullChainComponent (Component)

### PushableBlockComponent (Component)

Implements pushable block mechanics for an object. The pushable block must be activated and it can only be pushed to squares with pushable block floors.
* **:activate()** 	
* **:deactivate()** 	
* **:push(dir)** 	

### PushableBlockFloorComponent (Component)

Implements custom floor trigger for pushable blocks.
* **:activate()** 	
* **:deactivate()** 	
* **:getInitialState()** 	
* **:isActivated()** 	
* **:setInitialState(boolean)** 	
* **:toggle()** 	

### RangedAttackComponent (ItemActionComponent)

Implements missile attack action for items. Missile attacks require ammo that must be held in champion’s other hand.
* **:getAmmo()** 	
* **:getAttackPower()** 	
* **:getAttackSound()** 	
* **:getBaseDamageStat()** 	Get base statistic used for computing damage modifier (default “dexterity”)
* **:getDamageType()** 	Get damage type of the attack: “physical” (default), “cold”, “fire”, “poison” or “shock”
* **:getProjectileItem()** 	Get (optional) projectile item type that ammo is converted to when shot
* **:getRequiredLevel()** 	
* **:getSkill()** 	
* **:getSwipe()** 	
* **:setAmmo(string)** 	
* **:setAttackPower(number)** 	
* **:setAttackSound(string)** 	
* **:setBaseDamageStat(string)** 	Set base statistic used for computing damage modifier (default “dexterity”)
* **:setDamageType(string)** 	Set damage type of the attack: “physical” (default), “cold”, “fire”, “poison” or “shock”
* **:setProjectileItem(string)** 	Set (optional) projectile item type that ammo is converted to when shot
* **:setRequiredLevel(number)** 	
* **:setSkill(string)** 	
* **:setSwipe(string)** 	
RangedAttackComponent.onPostAttack(self, champion, slot) 	

### RangedBrainComponent (BrainComponent)

Implements AI for generic (stupid) ranged monsters.

### RatlingBossBrainComponent (BrainComponent)

Implements AI for the Ratling Boss.

### ReloadFirearmComponent (Component)

### RopeToolComponent (Component)

### RunePanelComponent (Component)

### ScriptComponent (Component)

Custom Lua script component. The script code may be embedded inside the component or in an external file.
* **:loadFile(filename)** 	
* **:setSource(source)** 	

### ScriptControllerComponent (Component)

### ScrollItemComponent (Component)

Displays a piece of text or an image in item’s tooltip.
* **:getScrollImage()** 	Get image shown when the scroll is examined
* **:getScrollText()** 	Get text shown when the scroll is examined
* **:getTextAlignment()** 	Get text alignment, “center” or “left”
* **:setScrollImage(string)** 	Set image shown when the scroll is examined
* **:setScrollText(string)** 	Set text shown when the scroll is examined
* **:setTextAlignment(string)** 	Set text alignment, “center” or “left”

### SecretComponent (Component)

Implements secret mechanics for an object. When the secret component is activated, it playes the secret found sound and increments the “secrets_found” statistics. Each secret can be triggered only once.
* **:activate()** 	

### SkeletonArcherBrainComponent (BrainComponent)

Implements AI for Skeleton Archers.

### SkeletonCommanderBrainComponent (BrainComponent)

Implements AI for Skeleton Commanders.

### SkyComponent (Component)

Placing an object with Sky component into a level makes it an outdoor level. Rendering parameters such as view distance and fog are set for outdoor rendering. The Sky component animates the light component attached to the same object to simulate day-night cycle. There should be only one Sky per level.
* **:getAmbientIntensity()** 	
* **:getFarClip()** 	
* **:getFogColor**1() 	
* **:getFogColor**2() 	
* **:getFogColor**3() 	
* **:getFogMode()** 	
* **:getFogRange()** 	
* **:getSunColor**1() 	
* **:getSunColor**2() 	
* **:getSunColor**3() 	
* **:getTonemapSaturation()** 	
* **:setAmbientIntensity(number)** 	
* **:setFarClip(number)** 	
* **:setFogColor**1(vec) 	
* **:setFogColor**2(vec) 	
* **:setFogColor**3(vec) 	
* **:setFogMode(string)** 	
* **:setFogRange(table)** 	
* **:setSunColor**1(vec) 	
* **:setSunColor**2(vec) 	
* **:setSunColor**3(vec) 	
* **:setTonemapSaturation(number)** 	

### SleepingMonsterComponent (Component)

### SlimeBrainComponent (BrainComponent)

Implements AI for Slimes.

### SmallFishControllerComponent (Component)

### SocketComponent (Component)

An attachment point for items. Wall hooks, sconces, statue’s hand could be sockets. A socket can hold a single item.
* **:addItem(item)** 	
* **:count()** 	
* **:getDebugDraw()** 	
* **:getItem()** 	
* **:setDebugDraw(boolean)** 	
SocketComponent.onInsertItem(self, item) 	
SocketComponent.onRemoveItem(self, item) 	
SocketComponent.onAcceptItem(self, item) 	

### SoundComponent (Component)

Dynamic sound source. A single GameObject can have multiple Sound components.
* **:fadeIn(time)** 	
* **:fadeOut(time)** 	
* **:getPitch()** 	
* **:getSound()** 	
* **:getSoundType()** 	
* **:getVolume()** 	
* **:play(sound)** 	
* **:setPitch(number)** 	
* **:setSound(name)** 	
* **:setSoundType(type)** 	
* **:setVolume(number)** 	
* **:stop()** 	

### SpawnerComponent (Component)

A Spawner dynamically spawns a new object when it’s activate method is called. After spawning an object the spawner goes into cooldown. After the cooldown time has elapsed, the spawner can be activated again.
* **:activate()** 	
* **:getCooldown()** 	
* **:getDisableSelf()** 	
* **:getMonsterLevel()** 	
* **:getSpawnedEntity()** 	
* **:setCooldown(number)** 	
* **:setDisableSelf(boolean)** 	
* **:setMonsterLevel(number)** 	
* **:setSpawnedEntity(string)** 	
SpawnerComponent.onActivate(self) 	

### SpellScrollItemComponent (Component)

Displays the gesture and information about a spell in item’s tooltip.
* **:getSpell()** 	
* **:setSpell(string)** 	

### StairsComponent (Component)

Transports the party and thrown items to another location in the game world. The target can be either a level below to above (set with setDirection method) or any location (set with setTeleportTarget).
* **:getDirection()** 	
* **:getTeleportTarget()** 	
* **:setDirection(string)** 	
* **:setTeleportTarget(level**, x, y, elevation) 	

### StatisticsComponent (Component)

### StonePhilosopherControllerComponent (Component)

### StunnedMonsterComponent (Component)

### SurfaceComponent (Component)

A support for placing items. Altars, alcoves and chests are typically surfaces.
* **:addItem(item)** 	
* **:count()** 	
* **:getDebugDraw()** 	
* **:getSize()** 	
* **:setDebugDraw(boolean)** 	
* **:setSize(vec)** 	
SurfaceComponent.onInsertItem(self, item) 	
SurfaceComponent.onRemoveItem(self, item) 	

### SwarmBrainComponent (BrainComponent)

Implements AI for swarm monsters.

### TeleporterComponent (Component)

Transports the party, monsters, items and spells to another location in the game world.
* **:getSpin()** 	
* **:getTeleportTarget()** 	
* **:getTriggeredByItem()** 	
* **:getTriggeredByMonster()** 	
* **:getTriggeredByParty()** 	
* **:getTriggeredBySpell()** 	
* **:setSpin(spin)** 	
* **:setTeleportTarget(level**, x, y, elevation) 	
* **:setTriggeredByItem(boolean)** 	
* **:setTriggeredByMonster(boolean)** 	
* **:setTriggeredByParty(boolean)** 	
* **:setTriggeredBySpell(boolean)** 	

### TentacleBrainComponent (BrainComponent)

Implements AI for Tentacles.

### TentacleHideComponent (Component)

### ThornWallComponent (Component)

### ThrowAttackComponent (ItemActionComponent)

Implements throw attack action for items. When thrown, a Projectile component is dynamically created and added to the thrown item.
* **:getAttackPower()** 	
* **:getAttackSound()** 	
* **:getBaseDamageStat()** 	Get base statistic used for computing damage modifier (default “strength”)
* **:getRequiredLevel()** 	
* **:getSkill()** 	
* **:getSwipe()** 	
* **:setAttackPower(number)** 	
* **:setAttackSound(string)** 	
* **:setBaseDamageStat(string)** 	Set base statistic used for computing damage modifier (default “strength”)
* **:setRequiredLevel(number)** 	
* **:setSkill(string)** 	
* **:setSwipe(string)** 	
ThrowAttackComponent.onPostAttack(self, champion, slot) 	

### TileDamagerComponent (Component)

A TileDamager damages party, monsters and obstacles in the same square when activated. TileDamagers can be one shot or cause damage as long as the target stays in the same space.
* **:getAttackPower()** 	Get strength of the attack
* **:getCameraShake()** 	Get whether camera should be shaked when party is hit
* **:getCastByChampion()** 	Get champion ordinal if the spell was cast by a champion
* **:getDamageFlags()** 	Get special damage flags
* **:getDamageType()** 	Get damage type of the attack: “physical”, “fire”, “cold”, “shock”, or “poison”
* **:getDestroyObject()** 	Get whether the game object with burst spell component should be destroyed when component is triggered
* **:getRepeatCount()** 	
* **:getRepeatDelay()** 	
* **:getScreenEffect()** 	Get name of the on-screen particle effect to play when party is hit
* **:getSound()** 	Get name of the sound effect to play
* **:setAttackPower(number)** 	Set strength of the attack
* **:setCameraShake(boolean)** 	Set whether camera should be shaked when party is hit
* **:setCastByChampion(number)** 	Set champion ordinal if the spell was cast by a champion
* **:setDamageFlags(number)** 	Set special damage flags
* **:setDamageType(string)** 	Set damage type of the attack: “physical”, “fire”, “cold”, “shock”, or “poison”
* **:setDestroyObject(number)** 	Set whether the game object with burst spell component should be destroyed when component is triggered
* **:setRepeatCount(number)** 	
* **:setRepeatDelay(number)** 	
* **:setScreenEffect(string)** 	Set name of the on-screen particle effect to play when party is hit
* **:setSound()** 	Set name of the sound effect to play
TileDamagerComponent.onHitChampion(self, champion) 	
TileDamagerComponent.onHitMonster(self, monster) 	
TileDamagerComponent.onHitObstacle(self, obstacle) 	

### Time
Time.currentTime() 	
Time.deltaTime() 	
Time.systemTime() 	

### TimerComponent (Component)

Timer component triggers its onActivate hook periodically. The timer inverval or period can be customized. Timers can act in one shot mode (disable self set) or running mode (disable self not set).
* **:getCurrentLevelOnly()** 	
* **:getDisableSelf()** 	
* **:getTimerInterval(number)** 	
* **:getTriggerOnStart()** 	
* **:pause()** 	
* **:setCurrentLevelOnly(boolean)** 	
* **:setDisableSelf(boolean)** 	
* **:setTimerInterval(number)** 	
* **:setTriggerOnStart(boolean)** 	
* **:start()** 	
* **:stop()** 	
TimerComponent.onActivate(self) 	

### TinyCritterControllerComponent (Component)

Implements the animation and behavior of tiny critters such as beach crabs.
* **:getSpeed()** 	Get speed
* **:getStrafing()** 	Get strafing (true or false)
* **:setSpeed(number)** 	Set speed
* **:setStrafing(boolean)** 	Set strafing (true or false)

### ToadBrainComponent (BrainComponent)

Implements AI for Swamp Toads.

### TorchHolderControllerComponent (Component)

Controller for torch holders. Requires Socket, Light, Sound and Particle components. The controller automatically spawns a new torch at the start of a new game and places it into the Socket component.
* **:getHasTorch()** 	
* **:setHasTorch(boolean)** 	

### TorchItemComponent (Component)

Makes an item a torch that burns until it runs out of fuel.
* **:getFuel()** 	Get fuel for torches and other light sources
* **:setFuel(number)** 	Set fuel for torches and other light sources

### TricksterBrainComponent (BrainComponent)

Implements AI for the Trickster.
* **:setState(state)** 	
TricksterBrainComponent.onThinkSpecial(self) 	

### TurtleBrainComponent (BrainComponent)

Implements AI for Turtles.

### TwigrootBrainComponent (BrainComponent)

Implements AI for Twigroots.

### UggardianBrainComponent (BrainComponent)

Implements AI for Uggardians.

### UggardianFlamesComponent (Component)

A flaming special effect for creatures. Requires Model component.
* **:getEmitFromMaterial()** 	
* **:getParticleSystem()** 	
* **:setEmitFromMaterial(string)** 	
* **:setParticleSystem(string)** 	
* **:stop()** 	

### UsableItemComponent (Component)

Makes an item Usable by right-clicking on it.
* **:getCanBeUsedByDeadChampion()** 	
* **:getEmptyItem()** 	
* **:getNutritionValue()** 	Get nutrition value, i.e. how much food is restored when item is consumed (range 0-1000)
* **:getRequirements()** 	
* **:getSound()** 	Get sound to play when item is consumed
* **:setCanBeUsedByDeadChampion(boolean)** 	
* **:setEmptyItem(string)** 	
* **:setNutritionValue(number)** 	Set nutrition value, i.e. how much food is restored when item is consumed (range 0-1000)
* **:setRequirements(table)** 	
* **:setSound(string)** 	Set sound to play when item is consumed
UsableItemComponent.onUseItem(self, champion) 	

### ViperRootBrainComponent (BrainComponent)

Implements AI for Viper Roots.

### WallTextComponent (Component)

Displays a piece of text in the center of the screen when the object is clicked on. Requires Clickable component.
* **:getHeight()** 	
* **:getWallText()** 	
* **:setHeight(number)** 	
* **:setWallText(string)** 	
WallTextComponent.onShowText(self) 	
WallTextComponent.onDismissText(self) 	

### WallTriggerComponent (Component)

A wall trigger is activated when a projectile hits a wall in the wall trigger’s square. The wall needs to have same facing as the wall trigger. When activated the wall trigger fires its onActivate hooks and connectors.
* **:getEntityType()** 	
* **:setEntityType(string)** 	
WallTriggerComponent.onActivate(self) 	

### WargBrainComponent (BrainComponent)

Implements AI for the Wargs.

### WaterSurfaceComponent (Component)

Updates the reflection buffer of a water object. There should be max one water surface component per level. Water reflection is very heavy on performance so use it wisely.
* **:getFogColor()** 	
* **:getFogDensity()** 	
* **:getPlaneY()** 	
* **:getReflectionColor()** 	
* **:getRefractionColor()** 	
* **:setFogColor(vec)** 	
* **:setFogDensity(number)** 	
* **:setPlaneY(number)** 	
* **:setReflectionColor(vec)** 	
* **:setRefractionColor(vec)** 	

### WaterSurfaceMeshComponent (Component)

Collects all water tiles in the level and creates an animated mesh covering all the tiles.
* **:getMaterial()** 	
* **:getUnderwaterMaterial()** 	
* **:getWaterLevel()** 	
* **:setMaterial(string)** 	
* **:setUnderwaterMaterial(string)** 	

### WizardBrainComponent (BrainComponent)

Implements AI for the Wizard.

### XeloroidBrainComponent (BrainComponent)

Implements AI for Xeloroids.

### ZarchtonBrainComponent (BrainComponent)

Implements AI for Zarchtons.