### Champion

Champion’s attributes, skills, traits, conditions and other statistics can be accessed through this class.
Champion objects can only be accessed through PartyComponent methods, for example: 

     party.party:getChampion(1) 

* **:addSkillPoints(amount)** 	
* **:addStatModifier(name, amount)** 	
* **:addTrait(name)** 	
* **:attack(number, boolean)** 	
* **:carriedItems()**
* **:castSpell(number)** 	
* **:consumeFood(amount)** 	
* **:damage(dmg, damageType)** 	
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
* **:insertItem(slot, item)** 	
* **:isAlive()** 	
* **:isArmorSetEquipped(name)** 	
* **:isBodyPartWounded(slot)** 	
* **:isDualWielding()** 	
* **:isReadyToAttack(number)** 	
* **:levelUp()** 	
* **:modifyBaseStat(name, value)** 	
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
* **:setBaseStat(name, value** 	
* **:setClass(class)** 	
* **:setCondition(name)** 	
* **:setConditionValue(name, value)** 	
* **:setEnabled(enabled)** 	
* **:setEnergy(energy)** 	
* **:setFood(food)** 	
* **:setHealth(health)** 	
* **:setName(name)** 	
* **:setPortrait(filename)** 	
* **:setRace(race)** 	
* **:setSex(sex)** 	
* **:setSkillPoints(points)** 	
* **:showAttackResult(any, string)** 	
* **:swapItems(slot**1, slot2) 	
* **:swapWeaponSets()** 	
* **:trainSkill(name, times)** 	
* **:upgradeBaseStat(name, value)** 	

### Config
* Config.getKeyBinding(action)
* Config.getRenderingQuality()

### Console
* Console.suppressWarnings(suppress)
* Console.warn(msg)

### DamageFlags
* DamageFlags.Impact = 1 	
* DamageFlags.OngoingDamage = 2 	
* DamageFlags.Champion1 = 4 	
* DamageFlags.Champion2 = 8 	
* DamageFlags.Champion3 = 16 	
* DamageFlags.Champion4 = 32 	
* DamageFlags.IgnoreImmunities = 64 	
* DamageFlags.HalveBackRowDamage = 128 	
* DamageFlags.CameraShake = 256 	
* DamageFlags.NoLingeringEffects = 512 	
* DamageFlags.DamageSourceIceShards = 1024

### Dungeon
* Dungeon.getMap(i) 	
* Dungeon.getMaxLevels() 	

### Editor
* Editor.isRunning()

### GameMode
* GameMode.advanceTime(amount) 	
* GameMode.completeGame(filename) 	
* GameMode.fadeIn(color, length) 	
* GameMode.fadeOut(color, length) 	
* GameMode.getTimeOfDay() 	
* GameMode.playStream(name) 	
* GameMode.playVideo(filename) 	
* GameMode.setCamera(camera) 	
* GameMode.setMaxStatistic(stat, max) 	
* GameMode.setStatistic(stat) 	
* **GameMode.setTimeOfDay(time)**   "time" is a decimal number between 0 and 1.99.  0 represents the break of dawn.  0.5 is noon.  1.0 is dusk.  1.5 is midnight.
* GameMode.showImage(filename) 	
* **GameMode.unlockAchievement("achievement")**  This will unlock a Steam achievement for Grimrock 2.  The achievement name does not directly correspond to what it is called in Steam.  I doubt modders can or even should really use this function.  But I added it for completeness.


### GameObject

GameObject is a container for Components. A GameObject has a position and orientation in the world.
* **:componentIterator()**
* **:createComponent(string)**
* **:destroy()**
* **:destroyDelayed()**
* **:getComponent(name)**
* **:getElevation()**
* **:getFullId()**
* **:getPosition()**
* **:getSubtileOffset()**
* **:getWorldForward()**
* **:getWorldPosition()** Returns a vector
* **:getWorldPositionY()**
* **:getWorldRotation()**
* **:playSound(name)**
* **:removeAllComponents()**
* **:removeComponent(component)**
* **:setPosition(x, y, facing, elevation, level)**
* **:setSubtileOffset(x, y)**
* **:setWorldPosition(vec)**
* **:setWorldPositionY(y)**
* **:setWorldRotation(…)**
* **:setWorldRotationAngles(x, y, z)**
* **:setWorldRotationAnglesWithOrder(x, y, z, order)**
* **:spawn(name)**

### GraphicsContext
* GraphicsContext.button(id, x, y, width, height) 	
* GraphicsContext.color(r, g, b, a) 	
* GraphicsContext.drawImage(image, x, y) 	
* GraphicsContext.drawImage2(image, x, y, srcX, srcY, srcWidth, srcHeight, destWidth, destHeight) 	
* GraphicsContext.drawParagraph(text, x, y, width) 	
* GraphicsContext.drawRect(x, y, width, height) 	
* GraphicsContext.drawText(text, x, y) 	
* GraphicsContext.font(font) 	
* GraphicsContext.keyDown(key) 	
* GraphicsContext.mouseDown(button) 	
* GraphicsContext.width 	
* GraphicsContext.height 	
* GraphicsContext.mouseX 	
* GraphicsContext.mouseY 	

### ItemSlot
* ItemSlot.Weapon = 1 	
* ItemSlot.OffHand = 2 	
* ItemSlot.Head = 3 	
* ItemSlot.Chest = 4 	
* ItemSlot.Legs = 5 	
* ItemSlot.Feet = 6 	
* ItemSlot.Cloak = 7 	
* ItemSlot.Necklace = 8 	
* ItemSlot.Gloves = 9 	
* ItemSlot.Bracers = 10 	
* ItemSlot.Weapon2 = 11 	
* ItemSlot.OffHand2 = 12 	
* ItemSlot.BackpackFirst = 13 	
* ItemSlot.BackpackLast = 32 	
* ItemSlot.MaxSlots = 32 	

### Map

Contains all entities (also known as GameObjects) of a dungeon level. Map size is currently always 32 by 32.
* **:allEntities()**
* **:checkLineOfFire(number, number, number, number, number)**
* **:checkLineOfSight(number, number, number, number, number)**
* **:checkObstacle(GameObject, facing)** Can return "door", "dynamic_obstacle", "obstacle", "wall" or nil
* **:checkObstacle2(GameObject, x, y, facing, elevation)**
* **:entitiesAt(x, y)**
* **:getAdjacentLevel(x, y, z)** The coordinates are relative
* **:getAutomapTile(x, y)**
* **:getCeilingElevation(x, y)**
* **:getElevation(x, y)**
* **:getHeight()**
* **:getLevelCoord()**
* **:getModuleHeight()**
* **:getName()**
* **:getWidth()**
* **:isBlocked(x, y, elevation)**
* **:isObstacle(x, y, elevation)**
* **:isVisited()**
* **:isWall(x, y)**
* **:mapToWorld(x, y)**
* **:setAutomapTile(x, y, automapNumber)** The automap number can be: 0=ground, 1=grassy_ground, 2=water, 3=wall, 4=rocky_wall, 5=trees or 6=chasm
* **:worldToMap(vec)**


### MersenneTwister
* **.create(seed)** 	
* **.random()** 	
* **.randomInt(min, max)** 	

### MaterialEx

Holds parameters of a rendering material. Materials can only be accessed from material definition’s onUpdate hooks.
* **:setParam(string, number)** 	
* **:setTexcoordScaleOffset(number, number, number, number)** 	
* **:setTexture(string, string)** 

### Time
* Time.currentTime() 	
* Time.deltaTime() 	
* Time.systemTime() 	